# Game Inspiration Cabin · 游戏灵感小木屋

A cozy 3D cabin for recording game inspiration. Switch the weather, listen to the rain or the snow-quiet, sit by the fire, and put every idea on the bookshelf as a book.

一间用来记录游戏灵感的 3D 小木屋。切换天气，听雨声或雪天的静，坐在炉边，把每个灵感当作一本书放上书架。

**Live demo:** https://axobeeeee.github.io/game-inspiration-cabin/

## Features

- **3D cabin** (three.js): fireplace, sofa, hot tea, a cat, a hanging lamp, a painting, and a window onto pine trees. Everything is clickable — add firewood, drink tea, pet the cat, toggle the lamp, click the window to change the weather, click a book to open an inspiration.
- **Bookshelf behind the sofa**, spines facing the room, so ideas are one tap away.
- **Six weathers** — sunny, rain, snow, starry night, fog, thunderstorm — with gradual light/fog/particle transitions and synthesized ambient sound (Web Audio): rain, snow-quiet wind, birdsong, crickets, dripping water, distant thunder, plus fireplace crackle.
- **Calm breathing mode**: 4s in, hold, 6s out, with the scene enlarged and ambient sound on.
- **Five viewpoints** (overview / window / fireplace / bookshelf / sofa), drag to look around with inertia, camera kept inside the cabin so it never clips through walls.
- **Three-layer inspiration organization**:
  1. **Theme** — created and categorized by you (a shelf)
  2. **Content** — recorded by you (a book)
  3. **Layering** — an AI reads each idea and breaks it down into core idea / core loop / mechanics / mood & art / narrative / interaction / social, with tags, a maturity read, and a suggested next step
- Brown-led palette (dark walnut, caramel, leather brown, warm wood, old paper, ink brown), 44px touch targets, press-and-release spring feedback, book pull-out animation.
- **Real AI layering, bring your own key**: open **AI 分层设置 (AI layering settings)** in the footer and paste your own API key. Any OpenAI-compatible API works (defaults: DeepSeek, `https://api.deepseek.com`, model `deepseek-chat`; base URL and model are editable). Your key is stored only in your browser's localStorage — never in the code, never uploaded to any server; requests go straight from your browser to the API endpoint you configured. No key? Layering falls back to local keyword rules, and each book is labeled AI 分层 or 本地规则 so you always know which one you're looking at. Existing books can be re-layered from their detail view.
- Data lives in your browser's localStorage, with JSON export for backup. No account, no server.

## AI 分层（自带 key）

页脚「AI 分层设置」里填上你自己的 API key，保存灵感时 AI 会真正读一遍内容，拆出核心想法、玩法机制、氛围叙事等层，并给出成熟度判断和下一步建议。支持任意 OpenAI 兼容 API（默认 DeepSeek `https://api.deepseek.com`，模型 `deepseek-chat`，地址和模型都可改）。**Key 只保存在你浏览器的 localStorage 里，不写进代码、不上传任何服务器**，请求由浏览器直连你填的 API 地址。没填 key 时由本地关键词规则兜底分层，每本书会标注是「AI 分层」还是「本地规则」；已有的书点开后可以「AI 重新分层」。

## Run locally

Open `index.html` in a browser. That's it — it's a single self-contained file (three.js is embedded, so it works offline; AI layering is the only feature that needs a network connection and your own API key).

## About

Built with AI assistance as part of learning game design and development: experiencing the full loop of making, operating, and designing games.
