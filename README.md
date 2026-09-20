# **Windows Troubleshooting Cheatsheet (Windows Problemų Sprendimo Vadovas)**

A simple, clean, single-page cheatsheet of common and useful Windows troubleshooting commands, tools, and shortcuts. Designed as a quick reference for IT professionals and power users.

<a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
<a href="https://copypaste.lt/"><img src="https://img.shields.io/badge/demo-live-brightgreen" alt="Live demo"></a>

<!-- TODO: add a screenshot, e.g. a "## Preview" heading followed by ![Preview](screenshot.png) -->

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Customization](#customization)
- [Local Development](#local-development)
- [How to Deploy](#how-to-deploy)
- [Contributing](#contributing)
- [License](#license)

[**View Live Demo**](https://copypaste.lt/)

## **Features**

* **🇱🇹 / 🇬🇧 Bilingual Support:** One-click toggle between Lithuanian (Default) and English. Language preference is saved in your browser. The default language can be changed — see [Customization](#customization).  
* **🌓 Dark Mode Support:** Automatically detects system preference and respects local storage overrides.  
* **📋 One-Click Copy:** Easily copy commands to your clipboard with visual feedback.  
* **📂 Categorized:** Commands grouped by Networking, System Health, Disk Management, PowerShell, Security, etc.  
* **⚡ Lightweight:** One index.html file plus one compiled CSS file, no JavaScript framework. Tailwind CSS is compiled automatically by GitHub Actions on every push.  
* **📊 Analytics Ready:** Integrated with Plausible Analytics (privacy-friendly).  
* **☕ Support:** Includes a "Buy Me a Coffee" widget.

## **Tech Stack**

* **HTML5**  
* **Tailwind CSS v4** (compiled with the Tailwind CLI, see [Local Development](#local-development))  
* **Vanilla JavaScript** (for logic and translations)  
* **Font Awesome** (for icons, loaded via CDN)

## **Customization**

### **Changing the Language Defaults**

The site defaults to Lithuanian (lt). To change the default language to English, edit the currentLang variable in the script section of index.html:

```js
let currentLang = localStorage.getItem('lang') || 'lt'; // Change 'lt' to 'en'
```

### **Analytics & Donations**

* **Analytics:** Search for plausible.io in index.html and replace the src or remove the script block if not needed.  
* **Buy Me a Coffee:** Search for buymeacoffee in index.html and change the link (href) to your own username, or remove the `<a>` block entirely.

## **Local Development**

The page uses a compiled Tailwind stylesheet (`style.css`), which is not stored in the repository. To preview the site on your computer (requires Node.js 20+):

```bash
npm install tailwindcss@4 @tailwindcss/cli@4
npx @tailwindcss/cli -i ./input.css -o ./style.css --watch
```

Leave that command running, then open `index.html` in your browser. Every time you save a change, `style.css` is rebuilt automatically (refresh the page to see it). Do not commit `style.css`; it is listed in `.gitignore` and GitHub Actions builds it during deployment.

## **How to Deploy**

You can host this site for free in just a few minutes.

### **Option A: GitHub Pages (Recommended)**

1. Fork this repository or upload the files to a new public repository.  
2. Go to **Settings** > **Pages**.  
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.  
4. Push to the `main` branch. The workflow in `.github/workflows/deploy.yml` compiles the CSS and publishes the site.  
5. To use your own domain, enter it under **Settings** > **Pages** > **Custom domain**.

### **Option B: Cloudflare Pages**

1. Log in to Cloudflare Dashboard.  
2. Go to **Workers & Pages** > **Create Application** > **Connect to Git**.  
3. Select your repository.  
4. **Build Settings:**  
   * **Framework preset:** None  
   * **Build command:** `npm install tailwindcss@4 @tailwindcss/cli@4 && mkdir -p dist && npx @tailwindcss/cli -i ./input.css -o ./dist/style.css --minify && cp index.html dist/`  
   * **Output directory:** `dist`  
   * If the build complains about the Node.js version, add an environment variable `NODE_VERSION` = `22`.  
5. Click **Save and Deploy**.

## **Contributing**

Contributions are welcome! Feel free to open an issue or submit a pull request with new commands, translations, or improvements.

## Feedback &amp; Issues

Found a bug or have a suggestion? <a href="https://github.com/madebymember/copypaste.lt/issues">Open an issue</a>.

## **License**

This project is open source and available under the <a href="./LICENSE">MIT License</a>.
