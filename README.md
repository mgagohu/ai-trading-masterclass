# 📈 AI Trading Masterclass

> A complete interactive guide for using AI to analyze markets, global news, and signals to make profitable trading decisions.

![AI Trading Masterclass](https://img.shields.io/badge/AI-Trading%20Masterclass-00FF88?style=for-the-badge&logo=chartdotjs&logoColor=black)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

---

## 🚀 Live Demo

👉 **[View Live on GitHub Pages](https://YOUR-USERNAME.github.io/ai-trading-masterclass)**

---

## 📚 What's Inside

The masterclass is organized into **6 interactive modules**:

| Module | Content |
|--------|---------|
| 🧠 **Foundations** | Trader's mindset, market drivers, daily AI loop |
| 🤖 **AI Tools** | Best AI tools, power prompts, research techniques |
| 📰 **News Analysis** | Reading news, global macro events, sentiment scoring |
| 📈 **Strategy** | Trade thesis building, 6 AI-powered strategies |
| 🛡️ **Risk Management** | Position sizing, golden rules, AI red flags |
| ✅ **Checklist** | Interactive pre-trade checklist, 30-day plan |

---

## 🛠️ Tech Stack

- **Pure HTML5, CSS3, Vanilla JavaScript** — zero dependencies, zero build tools
- **Google Fonts** — Syne + Space Mono
- **Fully responsive** — works on desktop, tablet, and mobile
- **No frameworks, no npm** — just open `index.html` and it works

---

## 📦 Project Structure

```
ai-trading-masterclass/
├── index.html          # Main application (single-file app)
├── README.md           # This file
├── LICENSE             # MIT License
├── .gitignore          # Git ignore rules
└── .github/
    └── workflows/
        └── deploy.yml  # Auto-deploy to GitHub Pages
```

---

## 🚀 Deployment (GitHub Pages)

### Option 1: Automatic (Recommended)

This repo includes a **GitHub Actions workflow** that automatically deploys to GitHub Pages on every push to `main`.

1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to **GitHub Actions**
4. Push any change — it deploys automatically ✅

### Option 2: Manual GitHub Pages

1. Go to your repo **Settings → Pages**
2. Set source to **Deploy from a branch**
3. Select `main` branch, `/ (root)` folder
4. Click **Save** — live in ~60 seconds ✅

### Option 3: Run Locally

```bash
# Clone the repo
git clone https://github.com/YOUR-USERNAME/ai-trading-masterclass.git

# Navigate into it
cd ai-trading-masterclass

# Open in browser (no server needed)
open index.html

# Or serve locally with Python
python3 -m http.server 8080
# Visit http://localhost:8080
```

---

## 🌐 Deploy to Other Platforms

### Netlify (drag & drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag the entire folder onto the Netlify dashboard
3. Done — live URL in seconds ✅

### Vercel
```bash
npm i -g vercel
vercel --yes
```

### Cloudflare Pages
1. Connect your GitHub repo on [pages.cloudflare.com](https://pages.cloudflare.com)
2. Build command: *(leave empty)*
3. Output directory: `/` (root)
4. Deploy ✅

---

## ✏️ Customization

All content lives in `index.html`. To customize:

- **Add new modules:** Duplicate a `.module` div block and edit the content
- **Change colors:** Edit CSS variables at the top of the `<style>` tag
- **Add new sections:** Add a new tab in the `.nav` div and a new `.section` div
- **Update prompts:** Search for `.prompt-box` divs to edit the AI prompt examples

---

## ⚠️ Disclaimer

> This project is for **educational purposes only**. Nothing here constitutes financial advice. Trading involves significant risk of loss. Always do your own due diligence and consult a licensed financial advisor before making investment decisions.

---

## 📄 License

MIT License — free to use, modify, and distribute. See [LICENSE](LICENSE) for details.

---

## 🤝 Contributing

Pull requests are welcome! If you have:
- New trading strategies to add
- Better AI prompts
- UI improvements
- Bug fixes

Please open an issue or submit a PR.

---

<div align="center">
  Made with ❤️ for traders who want to leverage AI intelligently
</div>
