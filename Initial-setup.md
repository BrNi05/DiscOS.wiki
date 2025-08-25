# Adding the bot to the first server

>**Using DiscOS means you’re cool with the [Terms of Service](https://github.com/BrNi05/DiscOS/blob/main/.github/TERMS_OF_SERVICE.md) and the [Privacy Policy](https://github.com/BrNi05/DiscOS/blob/main/.github/PRIVACY_POLICY.md).**

Make sure you followed all steps [here](https://github.com/BrNi05/DiscOS/wiki/Creating-your-bot). Now have a look at the link in section 5 and substitute the `Application ID` in it.

Paste the link in a browser and log in to Discord (if not already).

Here, select the server (you must have **Manage Server** permission) where you want DiscOS to be available.

> Remember, by adding your bot to a server, it won't automatically work. Slash commands have to be registered on the server (guild), which is automatically done during every startup. You can request manual registration as well by running `npm run setup` in DiscOS directory after building (`npm run build`).

Click **Continue**. Now, you will see the permissions DiscOS needs. **DO NOT** uncheck any of the boxes, as Discord API will just silently fail, rendering DiscOS unresponsive. Click **Authorize**.

On the Discord server, create a channel on which you want to use DiscOS commands. Let the bot or its role to use the channel. Right click on the channel and select **Copy Channel ID**, you will need it later.

# Automated initial setup

The rest of the setup process is automated. You can use the install script and by submitting data when promted, all files are going to be generated for you. Let's roll!

On the server you want DiscOS to run: `curl -fsSL https://raw.githubusercontent.com/BrNi05/DiscOS/main/setup/install.sh | sudo bash`.

> DiscOS can be hosted in several different ways. For detailed information about releases and installation options, check out the [releases wiki](https://github.com/BrNi05/DiscOS/wiki/Releases).