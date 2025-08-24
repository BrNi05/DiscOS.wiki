# Introduction

DiscOS provides a wide range of features that make server interaction quick and hassle-free.

> You (as a user) will be able to use `/dcos` slash commands. Admins have an other set of commands to use: `/admos` slash commands.

> For each command, you will be able to choose if the reply should be ephemeral or not. An ephemeral reply is only visible to you and Discord servers do not store it.

# Get access to use DiscOS

If you cannot yet use DiscOS commands, contact the DiscOS admin. If you are one and need to register a new user, follow [this](https://github.com/BrNi05/DiscOS/wiki/Using-DiscOS-%E2%80%90-admin) wiki page.

# User commands

## `/dcos exec`

Use this command to execute almost any command on the host as your local user.

> **cmd**: The Linux command.

> **hide**: Ephemeral reply (default) or not.

## `/dcos watch`

Use this command to periodically execute a given Linux command.

> **target**: the Linux command or path to an executable.

> **interval**: How much time should be spent between two executions. Default: 1000 ms, Limits: 500 - 5000 ms.

> **repeat**: How many executions to perform. Default: 20. Limits: 1 - 100.

> **hide**: Ephemeral reply (default) or not.

## `/docs read`

Use this command to read any type of file from the server. DiscOS will return it as an attachment or a markdown text message. DiscOS admins can configure DiscOS to instantly display certain kind of text-based messages - this is called QuickView. Have a look at the last 3 variables and their descriptions [here](https://github.com/BrNi05/DiscOS/blob/main/.env.example).

> **path**: The path to the file to read. You must have permission to do so.

> **hide**: Ephemeral reply (default) or not.

## `/dcos write`

Use this command to copy any type of file from your current machine to the server. DiscOS sets the file permission to `-rw-rw----` (660) and sets the owner as you and your user's group. DiscOS also normalizes line endings of files that are [recognised](https://github.com/BrNi05/DiscOS/blob/main/src/ext/langMap.ts) as text-based files.

> **file**: The file you want to copy.

> **path**: The path to the file on the server. Left empty, DiscOS will put it in your home directory with the uploaded files's name. You don't have to include the extension in the path, DiscOS can figure it out. Make sure you have write access on this path.

> **hide**: Ephemeral reply (default) or not.

## `/dcos clear`

Use this command to clear non-ephemeral DiscOS replies for your user.

> **lookback**: Choose how many messages to delete. This is not a required field. Default behavior: delete all.

> **hide**: Ephemeral reply (default) or not.

> **verbose**: Choose whether to receive a success reply and clear process statistics. This is not a required field. Default value: false.

## `/dcos debug`

Use this command to gather information about the state of DiscOS and the host. If something goes wrong, this feature can be especially valuable.

The current DiscOS configuration values are listed here, so you’ll know what behavior to expect during different operations.

> **hide**: Ephemeral reply (default) or not.

# Further reading

To better understand DiscOS workflows and functions, you are encouraged to read the [admin docs](https://github.com/BrNi05/DiscOS/wiki/Using-DiscOS-%E2%80%90-admin) and the [.env.example](https://github.com/BrNi05/DiscOS/blob/main/.env.example) file which contains important config variables.