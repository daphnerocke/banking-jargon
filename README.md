# JargonTax 🧾

A lighthearted B2B banking jargon auditor. Paste a URL, get roasted!

Built with plain HTML/CSS/JS + a Vercel Edge Function proxy to keep your Anthropic API key secure.

---

## Project structure

```
jargontax/
├── index.html        ← the full frontend (single file)
├── api/
│   └── analyse.js    ← Vercel Edge Function (proxies Anthropic API calls)
├── vercel.json       ← Vercel routing config
└── README.md
```

---

## Deploy to Vercel (5 minutes)

### 1. Push to GitHub
Create a new GitHub repo and push this folder:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/jargontax.git
git push -u origin main
```

### 2. Import into Vercel
- Go to [vercel.com](https://vercel.com) → **Add New Project**
- Import your GitHub repo
- Leave all build settings as default (no framework needed)
- Click **Deploy**

### 3. Add your Anthropic API key
After deploying, go to your project in Vercel:
- **Settings → Environment Variables**
- Add a new variable:
  - **Name:** `ANTHROPIC_API_KEY`
  - **Value:** `sk-ant-...` (your key from [console.anthropic.com](https://console.anthropic.com))
- Click **Save**
- Go to **Deployments → Redeploy** to apply the env var

That's it — your app is live with the API key safely stored server-side. ✅

---

## Locking down CORS (recommended)

Once deployed, update the `Access-Control-Allow-Origin` header in `api/analyse.js` to only allow your domain:

```js
'Access-Control-Allow-Origin': 'https://your-domain.vercel.app',
```

This prevents other sites from using your proxy.

---

## Getting an Anthropic API key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up / log in
3. Navigate to **API Keys → Create Key**
4. Copy and paste into Vercel as described above
