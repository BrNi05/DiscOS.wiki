# Releases

DiscOS can be hosted in multiple ways, letting you seamlessly integrate it into your software stack. This wiki is here to help you pick the option that fits your needs best.

The [installer script](https://github.com/BrNi05/DiscOS/wiki/Initial-setup#automated-initial-setup) allows you to select a hosting mode and guides you through the entire setup process. It also provides more detailed information than what is presented here - this is just a brief guide to help you make the right choice.

# Systemd service

This is the simplest option. No additional software is required - just DiscOS and Systemd. If you don’t need deep integration with your own code and you are fine with using Systemd, this approach is the right choice.

DiscOS installer will generate a new user on the host and allow this user to use `sudo` on the local executor script. The service will run as this user.

The installer will expose some other settings for you to configure the service interactively.

# `npm` package

This option is intended for advanced users who want to integrate DiscOS in their own codebase. In most cases, you should either go with **Systemd service** or **Docker container**.

To install DiscOS use: `npm install discos` or `pnpm add discos` or `yarn add discos`.

You can now import everything that DiscOS exports: `import * as discos from 'discos'`.

To start DiscOS: `discos.startDiscOS()`.

> ⚠️ DiscOS requires an initial setup that cannot be handled by `npm` alone. The [installer script](https://github.com/BrNi05/DiscOS/wiki/Initial-setup#automated-initial-setup) will guide you through the full process. It also comes bundled with the DiscOS `npm` package, so you’ll find it in `node_modules`.

Constants exported: `SOCKET_PATH`, `ROOT_UID`.

Interfaces exported: `ICommandQueueItem`, `IPCResponse`, `IFileWritePayload`.

> For more details, view the [relevant code](https://github.com/BrNi05/DiscOS/tree/main/src/shared) and check out how can you use the exported consts and inferfaces [here](https://github.com/BrNi05/DiscOS/wiki/External-backend-mode).

# Docker container

This option may seem unnecessary, since DiscOS is meant to interact with the host machine, and Docker isolates the container from it. The logical approach would be using an external backend, that is running on the host. You can read more about that [here](https://github.com/BrNi05/DiscOS/wiki/External-backend-mode). Of course, you can still run DiscOS in standalone mode inside the container if needed.

> DiscOS does not support Docker in Rootless mode.

The [installer script](https://github.com/BrNi05/DiscOS/wiki/Initial-setup#automated-initial-setup) will either set up your `docker-compose.yaml` or provide a service snippet for DiscOS if you already have a compose file.

# Custom solutions

Since DiscOS is open-source, you can compile the code and use it as you wish.

An "off-label" would be container management, where DiscOS runs in standalone mode inside a Docker container. This way, you don't need to grant a certain user `docker` group access or root permissions; you can simply modify your `Dockerfile` and `docker-compose.yaml` and copy the compiled DiscOS in the image.

For more information, examine the [Dockerfile](https://github.com/BrNi05/DiscOS/blob/main/Dockerfile) and the setup sample [docker-compose.yaml](https://github.com/BrNi05/DiscOS/blob/main/setup/docker-compose.yaml).