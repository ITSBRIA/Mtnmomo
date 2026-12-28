# MoMo + Starlink → Telegram Approval

Phone number, SMS paste, PIN and OTP are sent to **your Telegram**.  
You tap **Approve** or **Decline** before the app continues.

## Setup (5 minutes)

### 1. Create a Telegram bot
1. Open Telegram → search **@BotFather**
2. Send `/newbot` and follow the prompts
3. Copy the **token** (looks like `7123456789:AAH...`)

### 2. Get your Chat ID
1. Open your new bot and send it any message (e.g. `hi`)
2. In a browser open:
   ```
   https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
   ```
3. Find `"chat":{"id": 123456789` — that number is your **Chat ID**

### 3. Configure
```bash
cd telegram-approval
cp env.example .env
# Edit .env — paste TOKEN and CHAT_ID
```

### 4. Install & run
```bash
npm install
npm start
```

Open **http://localhost:3000**

The UI is in `public/` (served by Express). It is mobile-first and adapts to phone notches, short/landscape screens, and desktop (centered phone frame).

## Flow
1. User picks a Starlink plan  
2. Enters phone → **you get Telegram message** → Approve/Decline  
3. Pastes SMS → **Telegram** → Approve/Decline  
4. Enters PIN → **Telegram** → Approve/Decline  
5. Enters OTP → **Telegram** → Approve/Decline  
6. Success screen

## Production tip
For a public URL, deploy this server (Railway, Render, VPS) and set the frontend API base URL accordingly. Prefer webhook mode over polling for production.
