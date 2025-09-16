# 🚀 GPT-5 Codex Without API Keys

**Use GPT-5-Codex with your ChatGPT account. No API key needed. No costs. Just works.**

[![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue)](https://pages.github.com)
[![Security](https://img.shields.io/badge/Security-100%25%20Client--Side-green)](https://github.com)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

## 🔥 What is this?

This bypasses OpenAI's API to give you direct access to GPT-5-Codex model using your existing ChatGPT Plus account through the Codex CLI backend.

**No API keys. No rate limits. No costs.**

## 🎯 Quick Start (30 seconds)

1. **Get your auth token:**
   ```bash
   npm install -g @openai/codex
   codex login
   ```

2. **Visit the app:** [https://yourusername.github.io/gpt5-codex-app/](https://yourusername.github.io/gpt5-codex-app/)

3. **Upload** `~/.codex/auth.json`

4. **Start using GPT-5-Codex!**

## 🔒 Security

- **100% Client-Side**: Your token never leaves your browser
- **No Backend**: Check the source - it's a single HTML file
- **Verifiable**: Open DevTools Network tab - only requests go to `chatgpt.com`
- **No Tracking**: No analytics, no logs, no BS

## 🚀 Deploy Your Own (2 minutes)

### Option 1: GitHub Pages

1. Fork this repo
2. Go to Settings → Pages
3. Source: Deploy from branch (main)
4. Your URL: `https://[username].github.io/gpt5-codex-app/`

### Option 2: Local

```bash
git clone https://github.com/yourusername/gpt5-codex-app
cd gpt5-codex-app
open index.html
```

### Option 3: Any Static Host

Just upload `index.html` to:
- Netlify (drag & drop)
- Vercel
- Surge.sh
- GitHub Pages
- Literally anywhere that serves HTML

## 🛠️ How It Works

1. **Authentication**: Uses your Codex CLI token from `~/.codex/auth.json`
2. **Direct API**: Calls `https://chatgpt.com/backend-api/codex/responses`
3. **Model**: Uses `gpt-5-codex` with actual Codex instructions
4. **Streaming**: Real-time responses via Server-Sent Events

## 📊 Technical Details

```javascript
// The magic happens here
fetch('https://chatgpt.com/backend-api/codex/responses', {
    headers: { 'Authorization': `Bearer ${YOUR_TOKEN}` },
    body: JSON.stringify({
        model: 'gpt-5-codex',
        instructions: // Loaded from gpt_5_codex_prompt.md
        input: [{ type: 'message', role: 'user', content: [...] }],
        stream: true
    })
})
```

## 🎭 Model

- **GPT-5-Codex**: Enhanced coding-focused GPT-5 variant with actual Codex instructions

## ⚡ Features

- ✅ Real-time streaming responses
- ✅ Uses actual GPT-5-Codex instructions
- ✅ Beautiful UI with gradients
- ✅ Drag & drop file upload
- ✅ Chat history
- ✅ Clear token button
- ✅ Mobile responsive

## 🐛 Troubleshooting

**"Instructions are not valid"**
- Your token might be expired. Run `codex login` again.

**"Network error"**
- Check if you're logged into ChatGPT in your browser
- Try incognito mode

**Token expired?**
```bash
codex logout
codex login
```

## 📱 Share This

**Twitter:**
```
🚀 Access GPT-5-Codex without API keys

Just discovered how to use GPT-5-Codex with your ChatGPT account:
→ [link]

• No API costs
• No rate limits  
• 100% client-side

The future is here 🔥
```

**LinkedIn:**
```
Excited to share: Direct access to GPT-5-Codex without API keys!

Using the Codex CLI backend, you can now access GPT-5-Codex 
with just your ChatGPT account.

Try it: [link]
Source: [github]

#AI #GPT5 #OpenAI #Innovation
```

## 🤝 Contributing

PRs welcome! This is just HTML/CSS/JS - no build process needed.

## ⚖️ Legal

This uses the official Codex CLI authentication. You're using your own ChatGPT account. We don't store anything.

## 🙏 Credits

Built by hackers, for hackers. If this helps you, star the repo!

---

**Not affiliated with OpenAI. Use at your own risk. Don't be evil.**
