<!-- readme-gen:start:hero -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&text=Marina%20One&fontSize=58&fontAlignY=36&desc=Explore%20every%20floor%2C%20every%20hour%2C%20in%20360&descAlignY=56&descSize=18&fontColor=ffffff" width="100%" />

</div>
<!-- readme-gen:end:hero -->

<!-- readme-gen:start:badges -->
<div align="center">

![Status](https://img.shields.io/badge/status-live-22c55e?style=flat-square)
![Type](https://img.shields.io/badge/360-panorama_viewer-6366f1?style=flat-square)
![Deploy](https://img.shields.io/badge/deploy-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Last Commit](https://img.shields.io/github/last-commit/Sheshiyer/marina1-k?style=flat-square)
![Repo Size](https://img.shields.io/github/repo-size/Sheshiyer/marina1-k?style=flat-square)

<p>
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind,ts&theme=dark" alt="Tech Stack" />
</p>

</div>
<!-- readme-gen:end:badges -->

> **Marina One** is an immersive 360° tour of the Ashwin Sheth tower in **Bengaluru** — step onto any floor and watch the skyline change from **morning** to **evening** to **night**, right in the browser. No app, no plugins. Just drag to look around.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=2" width="100%" />

## ✨ The experience

<table>
<tr>
<td width="50%" valign="top">

### 🏙️ 5 floors
6th · 11th · 16th · 21st · 25th — each a full equirectangular capture from the real unit height.

</td>
<td width="50%" valign="top">

### 🌅 3 times of day
Morning, evening, and night — switch instantly to see the same view in different light.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 True 360°
Drag to pan, scroll to zoom, auto-rotate, fullscreen — powered by Pannellum + WebGL.

</td>
<td width="50%" valign="top">

### ⚡ Self-contained
One static folder — config inlined, images co-located. Deploys anywhere, loads instantly.

</td>
</tr>
</table>

| Floors | Morning | Evening | Night |
|:------:|:-------:|:-------:|:-----:|
| 6th · 11th · 16th · 21st · 25th | ✅ | ✅ | ✅ |

> **15 panoramas** · equirectangular 2:1 · downscaled to 8192×4096 for fast, GPU-friendly loading.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=2" width="100%" />

## 🚀 View it

It's a static site — serve the folder with anything:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Open the printed URL and click **“Click to explore.”** A live build is deployed on **Vercel**.

## 🧩 How it's built

This repo is the **built output** of the Panorama Platform (a multi-tenant 360° viewer). The viewer is a Vite + React SPA that renders Pannellum scenes from a config; here that config is **inlined into `index.html`** (`window.__PANORAMA_CONFIG__`) so the site is fully self-contained and deploys with zero build step.

<!-- readme-gen:start:tree -->
```
📦 marina1-k
├── 📄 index.html          # viewer shell + inlined config
├── 📄 config.json         # tenant config (floors × times × image keys)
├── 📂 _app/               # viewer bundles (JS/CSS)
├── 📂 vendor/pannellum/   # vendored Pannellum 2.5.6 (no CDN)
└── 📂 assets/             # 15 panoramas — <floor>f/<time>/360.jpg
    └── {6,11,16,21,25}f/{morning,evening,night}/360.jpg
```
<!-- readme-gen:end:tree -->

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=2" width="100%" />

<!-- readme-gen:start:footer -->
<div align="center">

Built for **Ashwin Sheth Group** · Marina One, Bengaluru

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%" />

</div>
<!-- readme-gen:end:footer -->
