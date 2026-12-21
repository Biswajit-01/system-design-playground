# 🏗️ System Design Playground

An interactive, visual playground for learning **system design concepts** — no installation, no build step. Just open the HTML file in a browser.

<p>
  <img alt="HTML" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="CSS" src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge">
</p>

## 🚀 Live Demo

> Replace this with your GitHub Pages URL after deployment:
>
> **https://YOUR_USERNAME.github.io/system-design-playground/**

## ✨ What is this?

A single, self‑contained HTML file that lets you **click, drag and toggle** through the core concepts of distributed systems. Every widget is interactive, and hovering over anything shows a short explanation with a real‑world example.

## 📚 Modules

| # | Module | What you can do |
|---|--------|-----------------|
| 01 | **Scaling** | Drag traffic, add servers, change capacity — watch utilisation and dropped requests live |
| 02 | **Load Balancing** | Compare Round Robin, Least Connections, Random and Weighted; kill servers and watch reroute |
| 03 | **Caching (LRU)** | PUT / GET keys, change capacity, watch evictions and hit rate |
| 04 | **CDN** | Click regions on a world map and compare origin vs. edge latency |
| 05 | **Replication** | Send writes and reads, tune replication lag, see eventual consistency |
| 06 | **Sharding** | Compare modulo vs. consistent hashing; add/remove nodes and count key movement |
| 07 | **CAP Theorem** | Click edges or vertices of the triangle to choose C, A, P |
| 08 | **Message Queues** | Adjust producers/consumers to create and drain backpressure |
| 09 | **Rate Limiting** | Token bucket: tune refill, capacity and request rate; fire bursts |
| 10 | **Full Architecture** | Click components for details, or animate a request through the whole stack |

## 🎯 Concepts covered

- Vertical vs. horizontal scaling
- Load balancing algorithms & health checks
- LRU caching and cache hit rate
- CDN edge caching & latency
- Primary / replica replication, replication lag, eventual consistency
- Sharding, modulo hashing vs. consistent hashing
- CAP theorem trade‑offs (CP vs. AP vs. CA)
- Queues, decoupling, backpressure
- Token bucket rate limiting
- End‑to‑end request flow in a scalable web architecture

## 🖥️ Run it locally

No dependencies. No build.

```bash
git clone https://github.com/YOUR_USERNAME/system-design-playground.git
cd system-design-playground
open index.html        # macOS
# xdg-open index.html  # Linux
# start index.html     # Windows
```

Or simply double‑click `index.html`.

## 🧠 Tips for learning

1. **Start with Scaling** — push traffic until it breaks, then fix it.
2. Use **Load Balancing** to see why "Least Connections" adapts to slow servers.
3. In **Sharding**, switch to Modulo hashing, add a node, and compare the "keys reassigned" %.
4. In **CAP**, click each edge and note which real systems appear.
5. Finish with **Full Architecture** → *Simulate request flow*.

## 🛠️ Tech stack

- **Vanilla HTML + CSS + JavaScript** — zero dependencies
- SVG for diagrams and animations
- CSS custom properties for light/dark theming
- No frameworks, no bundler, no CDN scripts

## 🌗 Features

- ✅ Fully interactive — sliders, buttons, clickable diagrams
- ✅ Hover tooltips with real‑world examples
- ✅ Light / dark mode toggle
- ✅ Responsive layout
- ✅ Works offline

## 🤝 Contributing

Ideas for new modules or improvements are welcome!
1. Fork the repo
2. Create a branch: `git checkout -b feature/my-module`
3. Commit your changes
4. Open a Pull Request

## 📄 License

MIT © YOUR_NAME