# Introducing external backend mode

As mentioned in the [Privacy Policy](https://github.com/BrNi05/DiscOS/blob/main/.github/PRIVACY_POLICY.md), using an external backend (EB) is one way to keep the source code untouched, so not creating a different product but adding more functions. This way, the [Terms of Service](https://github.com/BrNi05/DiscOS/blob/main/.github/TERMS_OF_SERVICE.md) still applies for your instance, and you can reference it on [Discord Developer Portal](https://discord.com/developers/applications).

However, there are much more relevant use cases for EB mode. For example, if you want to host DiscOS on a different server than the one you wish to control, EB mode is necessary. Similarly, if you choose to use the official DiscOS Docker image, you will most likely want to access the host rather than the container. Another relevant scenario is when you require additional response or authentication features that the built-in backend cannot provide.

> Feel free to [open](https://github.com/BrNi05/DiscOS/issues) **Feature Request** tickets if you miss some functionality from DiscOS backend.

In the following, I will present an example NestJS EB implementation. DiscOS expects these endpoints (`POST`, `PUT`), but you can set the backend URL in the `.env` file.

**DiscOS has a built-in security feature to defend against command spoofing attacks. In standalone mode, this type of attack is basically impossible, but in EB mode, if the EB endpoints are accessible by any client other than DiscOS, command spoofing is a real security issue, potentially leading to a malicious actor gaining root privileges on your server. As you will see below, this security feature uses an IPC server, so it can only be used if DiscOS and the EB is on the same machine. In not, then your EB cannot use this security feature and you should protect it's endpoints using other solutions (eg. IP whitelist, MAC-filtering, ufw rules, etc.).**

> Using this security feature is optional, but recommended.

> Fortunately, when running DiscOS in a Docker container, it is possible (and advised) to mount the socket in the container, so the backend can use the command validation feature - assuming the backend is running on the server where Docker is. The install script will guide you through.

> The reason why DiscOS uses an IPC server, instead of a webserver (that would solve this problem) is that this way there is no need for an open a port for inbound connections. Using a WebSocket would partially address this problem, but it would also introduce the need for opening ports, now on the EB server. One of the founding ideas was to make DiscOS as networking-friendly as possible, and these solutions would violate this core concept. For the vast majority of use cases, however, standalone mode is more than sufficient.

> Using the slash command `/admos safemode enabled: false`, command validation can be temporarily disabled.

**You are encouraged to check out the [networking documentation](https://github.com/BrNi05/DiscOS/wiki/Networking) as well.**

# Example - Module

```ts
import { Module } from '@nestjs/common';
import { ControlController } from './control.controller';
import { ControlService } from './control.service';

@Module({
  controllers: [ControlController],
  providers: [ControlService],
})
export class ControlModule {}
```

# Example - Controller

```ts
import { Controller, UseGuards, Post, Put, Body, Res, HttpCode } from '@nestjs/common';
import { Throttle } from '@nestjs/throttler';
import { ControlService } from './control.service';
import { Response } from 'express';

import { CommandDto } from 'src/dto/auth/exec.dto';
import { FileWriteDto } from 'src/dto/auth/filewrite.dto';

@Controller('control')
export class ControlController {
  constructor(private readonly controlService: ControlService) {}

  // Command exec for DiscOS (used by watch and read as well)
  @Throttle({ default: { limit: 120, ttl: 60000 } })
  @Post()
  @HttpCode(200)
  async handleCommand(@Body() dto: CommandDto, @Res() res: Response): Promise<void> {
    const buffer = await this.controlService.exec(dto.user.trim(), dto.cmd.trim());
    res.send(buffer);
  }

  // File upload for DiscOS
  @Throttle({ default: { limit: 5, ttl: 60000 } })
  @Put()
  @HttpCode(200)
  async handleFileWrite(@Body() dto: FileWriteDto): Promise<void> {
    return this.controlService.writeFile(dto.url.trim(), dto.path.trim(), dto.payload);
  }
}
```

# Example - CommandDto

```ts
import { IsString, Matches, IsNotEmpty } from 'class-validator';

export class CommandDto {
  @IsString()
  @IsNotEmpty()
  @Matches(/^\d{17,19}$/, { message: 'user must contain digits only' })
  user!: string;

  @IsString()
  @IsNotEmpty()
  @Matches(/\S/, { message: 'cmd field is malformed.' })
  cmd!: string;
}
```

# Example - CommandQueueItemDto

```ts
import { IsString, IsNotEmpty, Matches } from 'class-validator';
import type { ICommandQueueItem } from 'discos';

export class CommandQueueItemDto implements ICommandQueueItem {
  @IsString()
  @IsNotEmpty()
  @Matches(/^\d+$/, { message: 'user must contain digits only' })
  user!: string;

  @IsString()
  @IsNotEmpty()
  @Matches(/^dcos write to .+$/, { message: 'cmd field is malformed.' })
  cmd!: string;
}
```

# Example - FileWriteDto

```ts
import { IsString, IsNotEmpty, Matches, ValidateNested } from 'class-validator';
import { Type } from 'class-transformer';
import { CommandQueueItemDto } from './cmd-queue-item.dto';
import type { IFileWritePayload, ICommandQueueItem } from 'discos';

export class FileWriteDto implements IFileWritePayload {
  @IsString()
  @IsNotEmpty()
  @Matches(/^https:\/\/cdn\.discordapp\.com\/.+$/, {
    message: 'FileWrite: URL must be a valid Discord CDN URL.',
  })
  url!: string;

  @IsString()
  @IsNotEmpty()
  @Matches(/^[a-zA-Z0-9\-._/]*$/, {
    message: 'FileWrite: File path contains invalid characters.',
  })
  path!: string;

  @ValidateNested()
  @Type(() => CommandQueueItemDto)
  payload!: ICommandQueueItem;
}
```

# Example - Service

```ts
import { Injectable, InternalServerErrorException, ForbiddenException, Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { exec } from 'child_process';
import { promisify } from 'util';
import { readFile } from 'fs/promises';
import * as path from 'path';
import shellEscape from 'shell-escape'; // tscondig should have: "esModuleInterop": true

import { commandValidator } from './commandValidator';

import { ICommandQueueItem, ROOT_UID } from 'discos';

const execAsync = promisify(exec);

@Injectable()
export class ControlService {
  private readonly dbPath: string;
  private readonly logger = new Logger('ControlService');

  constructor(private readonly configService: ConfigService) {
    this.dbPath = this.configService.get<string>('DATABASE_PATH')!;
  }

  // Determines local user (based on Discord UID)
  async localUser(user: string): Promise<string> {
    try {
      // Handle root user (for admos root <command>)
      if (user === ROOT_UID) {
        return 'root';
      }

      const dbContent: string = await readFile(path.join(this.dbPath), 'utf-8');
      const dbParsed = JSON.parse(dbContent) as {
        users: Record<string, string>;
      };

      const serverUser: string = dbParsed.users[user];
      if (!serverUser) {
        this.logger.error(`Discord user ID ${user} not found in database.`);
        throw new InternalServerErrorException('User authentication failed. User not found.');
      }

      return shellEscape([serverUser]);
    } catch {
      this.logger.error('DiscOS CRITICAL ERROR: Database corrupted.');
      throw new InternalServerErrorException('DiscOS has encountered a critical error. Please contact the administrator.');
    }
  }

  // POST endpoint
  async exec(user: string, command: string): Promise<Buffer> {
    // Validate the command with DiscOS
    if (!(await commandValidator(user, command))) {
      this.logger.warn(`IPC validation failed for user ${user} and command: ${command}. Tampering or JSON parse errors occurred.`);
      throw new ForbiddenException('Payload validation failed.');
    }

    try {
      const cmd = shellEscape([command]);
      const serverUser = await this.localUser(user);
      const { stdout } = await execAsync(`sudo /usr/local/bin/cmdex ${serverUser} ${cmd}`, {
        encoding: 'buffer',
        maxBuffer: 1000 * 1000 * 1000 * 1.34, // Max buffer size: 1 GB (taking base64 encode overhead into account)
      });

      return stdout;
    } catch {
      this.logger.error('cmd-executor.sh failed. Command: ' + command);
      throw new InternalServerErrorException('Unknown error. Failed to execute command.');
    }
  }

  // PUT endpoint
  async writeFile(url: string, path: string, payload: ICommandQueueItem): Promise<void> {
    // Escaped path and URL
    const escapedPath: string = shellEscape([path]);
    const safeUrl = shellEscape([url]);

    // Validate the payload with IPC
    if (!(await commandValidator(payload.user, payload.cmd))) {
      this.logger.warn(`IPC validation failed for user ${payload.user} and path: ${escapedPath}. Possible tampering attempt.`);
      throw new ForbiddenException('Payload validation failed.');
    }

    // Check child process spawning
    try {
      const { stdout } = await execAsync(`sudo /usr/local/bin/cmdex root whoami`);
      if (stdout.trim() !== 'root') {
        this.logger.error('DiscOS CRITICAL ERROR: cmdex is broken.');
        throw new InternalServerErrorException('DiscOS has encountered a critical error. Please contact the administrator.');
      }
    } catch {
      this.logger.error('DiscOS CRITICAL ERROR: execAsync() failed.');
      throw new InternalServerErrorException('DiscOS has encountered a critical error. Please contact the administrator.');
    }

    // Get the server user based on the Discord UID
    const serverUser: string = await this.localUser(payload.user);

    // Check if the user provided path is (an existing) dir
    const isDirCmd = shellEscape([`[ -d ${escapedPath} ] && echo 1 || echo 0`]);
    let { stdout } = await execAsync(`sudo /usr/local/bin/cmdex ${serverUser} ${isDirCmd}`);
    if (stdout.trim() === '1') {
      throw new ForbiddenException('The provided path is an existing directory.');
    }

    // Test if the user has permission to write to the file (while creating the neccessary directories)
    const testPermissionCmd = shellEscape([`mkdir -p "$(dirname ${escapedPath})" && echo > ${escapedPath} && rm -f ${escapedPath}`]);
    ({ stdout } = await execAsync(`sudo /usr/local/bin/cmdex ${serverUser} ${testPermissionCmd}`));
    if (stdout.trim() !== '') {
      throw new ForbiddenException('No permission to write to the file (or to enter the directories).');
    }

    // Download the file from Discord CDN
    const curlCmd = shellEscape([`curl -fsSL ${safeUrl} -o ${escapedPath}`]);
    ({ stdout } = await execAsync(`sudo /usr/local/bin/cmdex ${serverUser} ${curlCmd}`));
    if (stdout.trim() !== '') {
      throw new InternalServerErrorException('Failed to download file from Discord CDN.');
    }

    // Set the file permissions to 660
    const getHomeCmd = shellEscape(['echo $HOME']);
    ({ stdout } = await execAsync(`sudo /usr/local/bin/cmdex ${serverUser} ${getHomeCmd}`));
    const userHomeDir: string = stdout.trim();

    const permCmd = shellEscape([`cd ${userHomeDir} && chown ${serverUser}:${serverUser} ${escapedPath} && chmod 660 ${escapedPath}`]);
    ({ stdout } = await execAsync(`sudo /usr/local/bin/cmdex root ${permCmd}`));
    if (stdout.trim() !== '') {
      throw new InternalServerErrorException('Failed to set file permissions.');
    }
  }
}
```

# Example - commandValidator

```ts
import * as net from 'net';

import { SOCKET_PATH } from 'discos';
import type { IPCResponse } from 'discos';

export function commandValidator(user: string, command: string): Promise<boolean> {
  return new Promise((resolve) => {
    const socket = net.createConnection(SOCKET_PATH);

    socket.on('connect', () => {
      socket.write(JSON.stringify({ user, cmd: command }));
    });

    socket.on('data', (data: Buffer) => {
      try {
        const res = JSON.parse(data.toString()) as IPCResponse;
        resolve(res.valid === true);
      } catch {
        resolve(false);
      } finally {
        socket.end();
      }
    });

    // Handles any kind of socket errors
    socket.on('error', () => {
      resolve(false);
    });
  });
}
```

As you can see, DiscOS exports types and constants, so your backend can be fully type-safe — making development smooth and hassle-free.

# Conclusion

Feel free to [open](https://github.com/BrNi05/DiscOS/issues) **Feature Request** tickets if you miss some functionality from DiscOS backend.

In case you have an idea or question about this topic, you can post it [here](https://github.com/BrNi05/DiscOS/discussions).
