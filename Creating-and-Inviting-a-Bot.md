### Creating a bot(s)
**You must repeat this step for each server you wish to track.**

First, navigate to [Discord's Developer Portal](https://discord.com/developers/applications), and create a new Application by selecting `New Application` in the top right of the page, and give your application a name:

![image](https://user-images.githubusercontent.com/24533882/189507820-b4a7fd79-5492-488c-b472-e6766a5b2b3d.png)

After you have created an Application for your discord bot, you will need to navigate to the Bot tab, and click `Add Bot`:

![image](https://user-images.githubusercontent.com/24533882/189507881-cc8a7990-a40f-4003-80f7-e64b81cdbab5.png)

After you have created your bot and named it, you will need to copy the bot's `Token` into your config by replacing `DiscordTokenHere` with your bots token.

**Please note: If you don't see a token, and only see a `Reset Token` button. You may need to reset the token to get it to show.

![image](https://user-images.githubusercontent.com/24533882/189507999-1218bbfa-650c-46ca-bda0-085c9a309b05.png)

![image](https://user-images.githubusercontent.com/24533882/188548745-78d978f5-652d-4a54-9fde-b490370ebc4f.png)

### Invite Your Bot
After all configuration steps have been taken, we must start the bot and invite them into our discord. The bot needs no special permissions due to its responsibility being to update its status. In order to invite your discord bot, you must replace `{clientID}` with your bots client ID in the URL below, this means you must also remove the curly braces too. If you do not know where to obtain your bot's client ID, navigate to the `General Information` tab on the Discord Developer Portal the bot you wish, and copy your Client ID from there.

```
https://discord.com/oauth2/authorize?client_id={clientID}&scope=bot
```

#### Example URLs

These invite links are to the PlayerCountDiscordBot tests. I use these for development, and sometimes leave them running in a docker instance on a server as long-running tests.

| Name | Link |
| ---- | -----|
| Steam | [Link](https://discord.com/oauth2/authorize?client_id=1016104260355764344&scope=bot) |
| CFX | [Link](https://discord.com/oauth2/authorize?client_id=1016104897608962119&scope=bot) |
| Scum | [Link](https://discord.com/oauth2/authorize?client_id=1016105274601390159&scope=bot) |
| Minecraft | [Link](https://discord.com/oauth2/authorize?client_id=1016105636381069312&scope=bot) |
| Battle Metrics | [Link](https://discord.com/oauth2/authorize?client_id=1016538606560616518&scope=bot) |