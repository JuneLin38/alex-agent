# Alex — Your Personal AI Agent 🤍

An iMessage-style personal assistant that lives on your iPhone home screen.
Powered by Claude AI. Manages your tasks, mood, energy, location, and schedule.

---

## 🚀 Deploy in 4 Steps

### Step 1 — Get an Anthropic API Key (5 min)
1. Go to https://console.anthropic.com
2. Sign up / log in
3. Click **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-...`)
5. Add $5 credit (lasts months for personal use)

---

### Step 2 — Put the code on GitHub (10 min)
1. Install [Git](https://git-scm.com) if you don't have it
2. Go to https://github.com → **New repository** → name it `alex-agent` → **Create**
3. Open Terminal / Command Prompt in this folder and run:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/alex-agent.git
git push -u origin main
```

---

### Step 3 — Deploy on Vercel (5 min)
1. Go to https://vercel.com → Sign up with GitHub
2. Click **Add New → Project** → import your `alex-agent` repo
3. Leave all settings as default → click **Deploy**
4. Once deployed, go to **Project Settings → Environment Variables**
5. Add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from Step 1
6. Go to **Deployments** → click **Redeploy** (so it picks up the key)
7. Your app is live at `https://alex-agent-xyz.vercel.app` 🎉

---

### Step 4 — Add to iPhone Home Screen (2 min)
1. Open Safari on your iPhone (must be Safari, not Chrome)
2. Go to your Vercel URL
3. Tap the **Share** button (box with arrow pointing up)
4. Scroll down → tap **Add to Home Screen**
5. Name it **Alex** → tap **Add**

Alex now has its own icon on your home screen and opens fullscreen — just like a real app! 📱

---

## 💻 Local Development

```bash
npm install
cp .env.example .env.local
# Add your API key to .env.local
npm run dev
```

Open http://localhost:5173

---

## 🔔 Bonus: Siri Shortcut Reminders (Optional)

Since PWAs on iOS have limited background notifications, use the **Shortcuts** app for reminders:

1. Open **Shortcuts** → tap **+**
2. Add action: **Open URL** → paste your Vercel URL
3. Add a **Personal Automation** trigger (e.g. "When I leave work location")
4. This will open Alex automatically at the right moment

---

## 🗂 Project Structure

```
alex-agent/
├── api/
│   └── chat.js          ← Serverless function (keeps API key secret)
├── src/
│   ├── main.jsx         ← Entry point
│   └── App.jsx          ← Full Alex UI + logic
├── index.html           ← PWA meta tags
├── vite.config.js       ← Vite + PWA plugin
├── vercel.json          ← Routing config
└── package.json
```

---

## ✨ Features
- 💬 iMessage-style chat with Alex
- ✅ Smart task tracking (priority, deadline, duration, required tools)
- 😊 Mood / energy / location context
- 🧠 Personalized "what should I do now?" suggestions
- 💾 Persistent memory (localStorage)
- 📱 PWA — installs on iPhone home screen
