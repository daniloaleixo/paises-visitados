<div align="center">

# ✈️ Países Visitados

### An interactive world map of every country you have been to.

Click countries to mark them, watch the map fill in, and keep count by continent.<br/>
No framework, no build step: just one static page and a Markdown list.

<br/>

![HTML5](https://img.shields.io/badge/HTML5-static-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-grid-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Build](https://img.shields.io/badge/build-none-2F7F73?style=for-the-badge)
![Language](https://img.shields.io/badge/idioma-pt--BR-009C3B?style=for-the-badge)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-B5452F?style=for-the-badge)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daniloaleixo)

<br/>

**[🌍 Open the live map](https://paisesvisitados.aereozen.com)**

**[Features](#-features)** ·
**[How it works](#-how-it-works)** ·
**[Quickstart](#-quickstart)** ·
**[Make it yours](#-make-it-yours)** ·
**[Credits](#-credits)**

<br/>

<img src="docs/preview.png" alt="Países Visitados: world map with visited countries in teal and the country list on the right" width="900"/>

</div>

---

## ✨ Features

<table>
<tr>
<td align="center"><h2>256</h2>countries and<br/>territories</td>
<td align="center"><h2>8</h2>regions, each with<br/>its own counter</td>
<td align="center"><h2>0</h2>dependencies<br/>at runtime*</td>
<td align="center"><h2>1</h2>Markdown file<br/>holds your data</td>
</tr>
</table>

<sub>* anime.js is vendored in the repo for the zoom animation.</sub>

- 🗺️ **Click to explore.** Click a country on the map and it zooms in smoothly. Click it again to zoom back out.
- ✅ **Mark as visited.** Click a name in the list and the country turns teal on the map.
- 📊 **Live counters.** A total in the header, plus `visited / total` for every region: Europa, Ásia, África, Oceania, América do Norte, América Central, América do Sul and Outros.
- 📱 **Works on phones.** The map sits on top and the list below on small screens.
- 🎨 **Travel-passport look.** Warm paper colours, serif headings and an ink-teal map.

> [!NOTE]
> Clicks on the live site are not saved: they reset when you reload. To keep your own map, fork the repo and edit [`countries.md`](countries.md) (see [Make it yours](#-make-it-yours)).

---

## 🧠 How it works

```mermaid
flowchart LR
    A[("🗜️ world.svg.gz<br/>compressed world map")] -->|DecompressionStream| C["🗺️ Map<br/>one SVG path per country"]
    B[("📝 countries.md<br/>- [x] BR Brasil")] -->|parse lines| D["🌎 Regions<br/>and Countries"]
    C --> E{{"Country<br/>links map path ↔ list item"}}
    D --> E
    E --> F["🖱️ hover · click to zoom<br/>click list to mark visited"]
```

Everything lives in [`script.js`](script.js):

| Class | What it does |
|---|---|
| `Country` | Holds one country's state and links its SVG `<path>` to its list entry, so hovering one highlights the other. |
| `Region` | Groups countries by continent for the list and the counters. |
| `Map` | Loads the map and the list, then animates the SVG `viewBox` with anime.js to zoom into a country. |

The map is identified by ISO 3166 two-letter codes (`BR`, `FR`, `JP`…), so each line in `countries.md` finds its shape by `id`.

---

## 🚀 Quickstart

```bash
git clone https://github.com/daniloaleixo/paises-visitados.git
cd paises-visitados

npm install && npm start        # light-server on http://localhost:8000
# or, with nothing to install:
python3 -m http.server 8000
```

Then open **http://localhost:8000**.

> [!TIP]
> Open it through a server, not as a `file://` page: the browser needs `fetch` to load the map and the list.
> It needs a browser with `DecompressionStream`: any recent Chrome, Edge, Firefox or Safari.

---

## 🎒 Make it yours

1. **Fork** this repo.
2. In [`countries.md`](countries.md), change `[ ]` to `[x]` for every country you have visited:

   ```markdown
   # América do Sul

   - [x] BR Brasil
   - [x] AR Argentina
   - [ ] BO Bolívia
   ```

3. **Publish** with GitHub Pages (Settings → Pages → deploy from `master`). To use your own domain, put it in [`CNAME`](CNAME). Otherwise, delete that file.

You can also move a country to another `# Region` heading, or rename a region. The list and its counters follow the file.

---

## 🗂️ Project structure

```text
paises-visitados/
├── index.html       # page shell, SEO and social meta tags
├── style.css        # passport theme (CSS variables + grid layout)
├── script.js        # Country / Region / Map classes, interactions
├── countries.md     # your data: one line per country
├── world.svg.gz     # compressed world map, paths keyed by ISO code
└── anime.min.js     # zoom animation
```

---

## 🙏 Credits

- Forked from **[aslushnikov/been](https://github.com/aslushnikov/been)**, translated into Portuguese (pt-BR) and restyled.
- World map shapes are based on [amCharts](https://www.amcharts.com/svg-maps/) SVG maps.
- Zoom animation by [anime.js](https://animejs.com/).

---

<div align="center">

### ☕ Support the project

This map is free and open source, and it will stay that way.<br/>
If it helped you remember your trips, or plan the next one, a coffee keeps the side projects going.

<a href="https://buymeacoffee.com/daniloaleixo" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="50"/></a>

<sub>Released under the <a href="LICENSE">Apache License 2.0</a></sub><br/>
<sub>Built with ✈️ and ☕ by <a href="https://github.com/daniloaleixo">@daniloaleixo</a></sub>

</div>
