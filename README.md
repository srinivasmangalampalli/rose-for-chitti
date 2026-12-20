# 🌹 A Rose for Chitti

**22,186 phrases. 117 languages. One rose. Made with love for Chitti. ❤️**

🌐 **Live website:** https://srinivasmangalampalli.github.io/rose-for-chitti/

A 3D rose where every petal, leaf and stem is made of text. Explore expressions of love across 117 languages, personalized with Chitti's name in the respective scripts.

The words fly in from every direction, pack into a glowing bud, grow a stem and bloom. Then the camera dives into the petals to read individual languages up close.

![A Rose for Chitti](docs/preview.jpg)

> Love has no language, yet every language knows how to express it.

---

## ✨ What it does

| Phase | What you see |
| --- | --- |
| **bud** | Thousands of phrases stream in from space and pack into a hot-pink bud |
| **stem** | A green stem, sepals and veined leaves grow word by word |
| **bloom** | The petals unfurl from outer to inner |
| **read** | The camera zooms onto words from different languages |
| **love** | Pull back to the full rose |
| **explore** | Orbit, zoom and search any language |

The page includes live counters, phase chips, a "now reading" language card and a terminal that logs languages as they appear.

## 🧠 How it works

- **Instanced text rendering:** The rose is created using text rather than a conventional 3D rose model.
- A **4096×4096 glyph atlas** is generated on a canvas at startup using Google Noto fonts.
- **Custom GLSL shaders** morph each word from scattered to bud to bloom positions.
- A **timeline** drives the camera path, bloom progress and UI.

## 🚀 Run it locally

You need [Node.js](https://nodejs.org) 18 or newer and an internet connection for the fonts.

```bash
git clone https://github.com/srinivasmangalampalli/rose-for-chitti.git
cd rose-for-chitti
npm install
npm run dev
```

Open http://localhost:5173.

## 🎮 Explore it yourself

After the intro plays, or when you hit **skip intro**, the rose is yours to explore.

| Do this | To |
| --- | --- |
| **Drag / scroll** | Rotate around the rose / zoom in and out |
| Type in **search** | Find any of the 117 languages |
| **Enter** / click a result | Fly the camera to a word on the petals |
| **Esc** / **overview** | Return to the whole rose |
| **Space** / **replay** | Play the intro again |
| **F** / **fullscreen** | Toggle fullscreen |

## 🎬 Export the reel as MP4

Rendering uses headless Chrome and [ffmpeg](https://ffmpeg.org).

```bash
npm run render
npm run stills
```

## 🛠 Make it yours

| Want to change… | Edit |
| --- | --- |
| Languages and phrases | `src/rose/data/languages.ts` |
| Caption, chips and layout | `index.html`, `src/style.css` |
| Terminal log lines | `buildLog()` in `src/ui.js` |
| Rose shape, colours and bloom timing | `src/rose/graphics/` |
| Camera and animation timing | `src/main.js` |

## 📁 Project structure

```text
index.html
src/main.js
src/ui.js
src/style.css
src/rose/
  data/languages.ts
  graphics/
render.mjs
```

## ❤️ About this project

This is a personalized creative-coding project dedicated to Chitti.

A digital rose, built with code, carrying expressions of love across 117 languages.

**Made with love by Srinivas. ❤️**

### Original project credit

This project is adapted from the open-source Rose of 117 Languages project by Rohit / CodeSmash.

Original project: https://github.com/rohitn22595/rose-of-117-languages

Please retain the original license and copyright notices.

## 📄 License

See [LICENSE](LICENSE) for the MIT License and original copyright notice.
