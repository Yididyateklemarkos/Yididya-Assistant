# Lotwise assistant setup

1. In Telegram, open @BotFather, send /newbot and copy the token. In the bot's settings, turn on Business Mode (it may be labelled Secretary Mode or Chat Automation).
2. Get your numeric Telegram ID (for example from @userinfobot).
3. Create a free Postgres database at neon.tech and copy the connection string.
4. Upload bot.py and requirements.txt to a private GitHub repo.
5. On render.com create a free Web Service from that repo.
   Build command: pip install -r requirements.txt
   Start command: python bot.py
6. Add these environment variables:
   BOT_TOKEN, OWNER_ID, DATABASE_URL, GEMINI_API_KEY
   (get the key free at aistudio.google.com)
   WEBHOOK_SECRET (any long random string of letters and numbers)
7. Open your new bot and press Start, so it can message you.
8. In Telegram settings, open Chat Automation (or Business, then Chatbots), add the bot's username, allow it to reply, and choose which chats it covers. Start with new, non-contact chats only.

Test from a second account before using it with real contacts.

Notes
- When you type in a chat yourself, the bot stops replying there.
- To restart it for a chat, send your bot: /resume followed by the number in the alert.
- Render's free service sleeps when idle, so the first reply can be slow.
- Google may use free tier chats to improve its products. Move to a paid key before handling confidential details.
- If the free limit is hit, the bot hands the chat to you.
- Optional: set GEMINI_MODEL to change the model.
