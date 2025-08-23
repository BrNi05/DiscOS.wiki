# How to create your Discord bot

1. Visit the [Discord Developer Portal](https://discord.com/developers/applications). Log in or sign up.

2. If you plan to use the bot on more than 100 servers, create a team and verify yourself.

2. Click **New Application**. Give it a name and select your user or a team as the owner.

3. Your can now upload app icon, name it (DiscOS) and maybe even add a description.
   > Notice the **Application ID** field. You will need that later in your `.env`.

   > If you plan to use the bot on more than 100 servers, provide a link for [Terms of Service](https://github.com/BrNi05/DiscOS/blob/main/.github/TERMS_OF_SERVICE.md) and [Privacy Policy](https://github.com/BrNi05/DiscOS/blob/main/.github/PRIVACY_POLICY.md).

4. Select **Installation** on the sidebar. Set **Install Link** to **None**.
   > The install link to use instead: `https://discord.com/oauth2/authorize?client_id=......&permissions=2214718464&scope=bot%20applications.commands`
   
   > Replace `......` with your **Application ID**.
   
   > 2214718464 is the permission integer. You will see what permissions does it mean when joining the bot to a server.

5. Select **Bot** on the sidebar.
   - Upload an icon and banner. You can use [these](https://github.com/BrNi05/DiscOS/tree/main/media).
   - Set username (to DiscOS).
   - Reset the **Token** and then copy it to your .env or anywhere safe.
   - Turn off **Public bot**.
   - Turn on all 3 **Privileged Gateway Intents**: **Presence Intent**, **Server Members Intent**, **Message Content Intent**.

     > Discord API will fail silently if these settings are misconfigured.

6. Select **App Verification** on the sidebar and review **Verification Qualifications** to complete verification.

7. Nice job! Now you have a Discord bot that can use DiscOS.