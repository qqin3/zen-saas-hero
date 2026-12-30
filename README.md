# Zen SaaS Hero — 随现实时间变色的官网首屏

Zero-dependency time-of-day adaptive SaaS landing hero with Morning / Sunset / Midnight themes, Bayer dithered reveal transition, floating blossom petals, and interactive canvas lighting.

零依赖昼夜自适应 SaaS 官网首屏：支持晨 / 暮 / 夜三套场景随现实时间切换、Bayer 像素抖动开场转场、飘落花瓣与沉浸式界面渐显编排。

- **Live Demo / 在线预览**: https://qqin3.github.io/zen-saas-hero/
- **Tech Stack**: Pure HTML5 / CSS3 / Canvas 2D (Zero build step, zero external dependencies)

## Files

| File | Description |
| --- | --- |
| `index.html` | Standalone zero-dependency landing hero (open via local HTTP server or GitHub Pages) |
| `bg_morning.jpg` | Morning zen garden backdrop |
| `bg_sunset.jpg` | Golden-hour sunset backdrop |
| `bg_night.jpg` | Midnight moonlight backdrop |
| `DESIGN.md` | Visual & motion design specification |

## Quick Start

Because `index.html` draws local backdrop images onto `<canvas>`, serve the folder with any static server:

```bash
python -m http.server 8080
```

Then open `http://127.0.0.1:8080` in your browser.

## License

MIT
