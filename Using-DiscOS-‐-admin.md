# Introduction

DiscOS includes powerful admin features that let you manage both your server and DiscOS itself.

> IMPORTANT: A DiscOS admin has root privileges on the host system. In the following, assume that a DiscOS admin is also a host admin. Naturally, a host admin could grant themselves DiscOS admin permissions, so in practice, the two types of admin are largely interchangeable.

All admin commands receive an ephemeral reply from DiscOS, visible only to you. This safety feature helps prevent accidental disclosure of sensitive information.

# Admin commands

## `/admos mode`

Use this command to switch between using DiscOS with an external backend or in standalone mode with the built-in backend.

> **standalone**: If set to true, DiscOS will run in standalone mode. If not, DiscOS will use the external backend to execute commands.

## `/admos safemode`

Use this command to enable or disable command validation (also known as spoofing protection). When using DiscOS with an external backend, it is recommended to have this enabled. Standalone mode does not utilize command validation, the setting is ignored then. See the relevant [docs](https://github.com/BrNi05/DiscOS/wiki/External-backend-mode) for further details.

> **enabled**: If set to true, DiscOS will validate commands received by the external backend. If not, validate requests will always get a positive response.

## `/admos lockdown`

Use this command to (temporarily) restrict the usability of DiscOS.

> **enabled**: If set to true, only DiscOS admins will be able use the `/dcos` (and `/admos`) slash commands, normal users won't.

## `/admos clear`

Use this command to clear non-ephemeral DiscOS replies for any user.

> **user**: Choose which user's command replies to delete. This is not a required field. Default behavior: clear for all users (for you as well).

> **lookback**: Choose how many messages to delete. This is not a required field. Default behavior: delete all.

> **verbose**: Choose whether to receive a success reply and clear process statistics. This is not a required field. Default value: false.

## `/admos root`

Use this command to execute almost any command on the host as root.

> **cmd**: The Linux command.

## `/admos lsu`

Use this command to list all users (and their corresponding host accounts) who are authorized to use DiscOS commands (`/dcos`).

## `/admos usermgmt`

Use this command to add / remove DiscOS users.

> **user**: Select which user do you want to add / remove.

> **local_user**: Select which user account can the selected Discord user use on the host. When deleting, use any dummy values here.

> **operation**: If set to true, the selected user (and local_user) will be added to DiscOS user database (if not already). If set to false, the opposite will happen.

## `/admos lsa`

Use this command to list all admins who are authorized to use DiscOS admin commands (`/dcos` and `/admos`).

## `/admos adminmgmt`

Use this command to add / remove DiscOS admins.

> **user**: Select which user do you want to add / remove (as admin).

> **operation**: If set to true, the selected user will be added to DiscOS admin database (if not already). If set to false, the opposite will happen.

## `/admos chmgmt`

Use this command to add / remove channels where DiscOS commands can be used. DiscOS should always be enabled on at least one channel.

> **channel**: Select which channel do you want to add / remove.

> **operation**: If set to true, the selected channel will be added to DiscOS channel database (if not already). If set to false, the opposite will happen.

## `/admos kill`

Use this command to shut down DiscOS. The bot won't disappear from the servers, but it won't respond to commands.

# Environment variables

Your `.env` file will be set up by the [install script](https://github.com/BrNi05/DiscOS/blob/main/setup/install.sh) and the [.env.example](https://github.com/BrNi05/DiscOS/blob/main/.env.example) contains documentation for each variable, however it's good to mention this topic here.

> Environment variables cannot be modified by `/admos` slash commands. To do so, you need to edit the `.env` file, then restart DiscOS.

> The content of `.env` is validated before DiscOS starts. Potential error messages could appear in various places depending on your config.

# User commands

DiscOS admins can use all [user commands](https://github.com/BrNi05/DiscOS/wiki/Using-DiscOS-%E2%80%90-user). Be sure to check out linked docs as well.