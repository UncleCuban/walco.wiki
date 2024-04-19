# Welcome to the WALCO wiki
![WALCO_banner](https://github.com/UncleCuban/walco/assets/137463022/f3f5e77b-0105-49c8-83a7-01e71ecd02bf)

Yes, I was super original with the name of my **Wal**-let **Co**-llector bot. I know!

Anyhow. Here are some instructions for you, who want to collect wallet addresses from the partakers of your project on the SEI Network, and don't wanna waste so much time doing this manually, one by one. I made a tool that will take this load off your shoulders.

## Introduction
WALCO is designed to simplify the process of collecting wallet addresses on Discord. It integrates seamlessly with Google Sheets to provide a smooth experience for admins and users, making it the perfect tool for communities that handle cryptocurrency transactions or need a reliable way to gather and manage digital wallet information.

### tl,dr:
* WALCO collects wallet addresses and stores them in Google Sheets.
* Set up the bot by sharing a Google Sheet with the bot's email and configuring it via the `/setup` command.
* Use commands like `/wallet-collector`, `/wallet-checker`, and `/wallet-editor` to manage wallet data.
* Ensure bot permissions are properly configured in your Discord server settings.

## Detailed Description
WALCO is a Discord bot that automates the collection and management of $SEI wallet addresses. It uses a Google Sheets backend to provide administrators with an easy way to monitor submissions and maintain records. This bot is ideal for NFT projects about to launch the mint of a new collection, cryptocurrency airdrops, and any other context where wallet management is necessary.

### Instructions
#### Initial Setup
1. Create a Google Sheets file:
* Make a new Google Sheet to store the wallet addresses.
* Share this sheet with the bot’s service account email, which you can get by running the `/info` command, and grant it 'Editor' permissions.
2. Configure the Bot:
* Use the `/setup` command in your Discord server to link the Google Sheet with WALCO.
* Follow the prompts to enter the Sheet's unique ID and the name of the worksheet where data should be collected.
3. Verify Settings:
* Ensure all configurations are correct to prevent data mishandling.
4. Permissions:
* Adjust the bot’s integration permissions in your server to limit command use to certain roles or channels via Server Settings > Integrations > WALCO.
#### Commands/Usage
* `/info` **(Admin only)**: Get all the info you need to start setting up the bot on your server.
* `/setup` **(Admin only)**: Configure the bot with the necessary Google Sheet details.
* `/wallet-collector`: Users can submit their SEI wallet address.
* `/wallet-checker`: Users can check the wallet address they have submitted.
* `/wallet-editor`: Users can edit their previously submitted wallet address.
### Conclusion
WALCO is built to offer ease and efficiency for Discord communities in managing digital wallets. By automating data collection and integration with Google Sheets, WALCO saves time and reduces errors, making it a valuable tool for community administrators.
### Does this sound like something you need?
* Here is the **[Invite URL](https://discord.com/oauth2/authorize?client_id=1229856432846012488&permissions=8&scope=bot)**
## Support and Socials
For further assistance or to report issues, you can contact the bot developer directly:

Developer Contact: [@UncleCuban](https://x.com/unclecuban)
