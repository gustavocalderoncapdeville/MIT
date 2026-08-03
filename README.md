# Pirate Discord Bot

This repository contains a minimal Discord bot named "Pirate" that replies "Hola hello" whenever it receives the exact message `Hello`.

Files added:
- bot.py — the bot implementation (discord.py)
- requirements.txt — Python dependencies
- .env.example — example environment variables

Setup
1. Create a Discord bot in the Developer Portal and copy its token.
2. Copy `.env.example` to `.env` and fill in `DISCORD_TOKEN` (and optionally `CLIENT_ID`).
3. Install dependencies:
   python -m pip install -r requirements.txt
4. Run the bot:
   python bot.py

Notes
- Ensure the "Message Content Intent" is enabled in the bot's settings if you want the bot to read raw messages.
