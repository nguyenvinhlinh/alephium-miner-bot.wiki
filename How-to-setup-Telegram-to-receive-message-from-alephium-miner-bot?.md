# How to setup Telegram to receive message from alephium miner bot?

In the end of this post, you will have the following parameters which then be used in the `alephium-miner-bot` release.
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## Solution 1: Make your own telegram bot
You will need to make your telegram bot.You can follow this [tutorial here](https://core.telegram.org/bots#6-botfather). I will assume that your bot named `@my_alph_bot`
The `token` (example: `110201543:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw`) mentioned in the tutorial above is `TELEGRAM_BOT_TOKEN` 

Then, in telegram, you need to make a new group and add your bot to this group chat. This group chat's id refers to the parameter named `TELEGRAM_CHAT_ID`. 

To extract the `chat-id`, you will need to do the following steps: 
(credit to: apadana, [stackoverflow](https://stackoverflow.com/a/38388851))
- 1. In your new group, send a message with content `/my_id @my_alph_bot` 
- 2. Invoke an api [POST]`https://api.telegram.org/bot{{bot_token}}/getUpdates`. In the response, looking for data trunk looks like the following trunk. Now, you have the `TELEGRAM_CHAT_ID`, for example `-123456678`
```json
{
  "chat": {
    "id": "-123456678",
    "title": "Your ALPH Group Name",
    "type": "group",
    "all_members_are_administrators": true
  }
}
```

## Solution 2: Use my bot named `@alephium_miner_bot`
I will update this solution later on.

## References
- Telegram Bot - how to get a group chat id?, apadana 2016, https://stackoverflow.com/a/38388851