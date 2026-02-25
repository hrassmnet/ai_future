# AI Futures — Choose Your Timeline

An interactive speculative fiction experience. Pick an AI future and Claude narrates the world that followed.

## Five Timelines

| # | Scenario | Year |
|---|----------|------|
| 01 | **AI Hits a Wall** — The hype dies. A second winter descends. | ~2031 |
| 02 | **China Wins** — Beijing's models dominate global infrastructure. | ~2035 |
| 03 | **Anthropic's Quick View** — Safety-first becomes the dominant paradigm. | ~2033 |
| 04 | **Slow Integration** — AI is everywhere, like electricity. Until it stops. | ~2045 |
| 05 | **The Singularity** — The last timeline humans wrote. | ??? |

## Setup

1. Clone this repo
2. Open `index.html` in a browser — it works immediately with built-in narratives
3. **Optional:** To enable live AI narration, open `index.html` and add your Anthropic API key:
   ```js
   const ANTHROPIC_API_KEY = 'sk-ant-...';
   ```
   Get a key at [console.anthropic.com](https://console.anthropic.com)

## Deploy

Drop the folder into [Vercel](https://vercel.com) or enable GitHub Pages under **Settings → Pages → Deploy from main branch**.

## Stack

- Pure HTML/CSS/JS — zero dependencies
- Anthropic API (optional) for live Claude narration
- Google Fonts (Syne + Space Mono)

---

Built with curiosity about where this is all going.
