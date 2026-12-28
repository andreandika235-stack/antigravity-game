# 🚀 ANTIGRAVITY — 3D Neon Gravity Survival

![Web Game CI](https://github.com/andreandika235-stack/antigravity-game/actions/workflows/ci.yml/badge.svg)

Game 3D WebGL ringan berbasis **HTML5 + Three.js (r128)** tanpa *build tools* berat — dirancang dari spesifikasi *Google AI Studio* dan dioptimalkan agar berjalan mulus **60 FPS**.

## Gameplay & Fitur Fisika
- **Navigasi Pesawat Neon:** Ikuti kursor mouse / sentuhan layar dengan proyeksi *Raycaster* pada bidang `Y = 0` lengkap dengan kemiringan (*banking*) dinamis.
- **3 Tipe *Gravity Wells* (`F = G * mass / distance²`):**
  - **Tier 1 (Standard):** Pusaran gravitasi ungu penarik pesawat.
  - **Tier 2 (Skor 10+ • Pulsing):** Pusaran berdenyut dengan kekuatan tarik bergelombang.
  - **Tier 3 (Skor 25+ • Binary):** Sepasang inti gravitasi merah yang saling mengorbit.
- **Antigravity Shield (`SPACEBAR` / Tahan Sentuhan):** Mendorong balik seluruh *gravity well* dalam radius `5.0` (menguras energi `20%/detik`, pulih otomatis `5%/detik`).
- **Near-Miss Shockwave (`< 2.0m`):** Bonus `+1` poin disertai *camera shake* dan kilatan tepi layar.

## Cara Bermain Lokal
Buka `antigravity_game.html` (atau `index.html`) langsung di browser modern seperti **Brave**.
