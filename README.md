# 🚀 ANTIGRAVITY v2.0 — PBR, Post-FX & Weapons Edition

![Web Game CI](https://github.com/andreandika235-stack/antigravity-game/actions/workflows/ci.yml/badge.svg)

Game 3D WebGL satu berkas berbasis **HTML5 + Three.js (`v0.160.0` ES Modules)** — lengkap dengan pipeline material **PBR**, **Post-Processing**, **3 Senjata**, **Item Power-Up**, dan **Hangar Modifikasi Pesawat**.

- **Main Langsung (GitHub Pages):** https://andreandika235-stack.github.io/antigravity-game/

## 12 Fitur Visual PBR & Post-Processing
1. **Photo Texture (`map`)** — Tekstur titanium-armor 512×512 prosedural.
2. **Normal Map (`normalMap`)** — Peta normal Sobel tangent-space 3D pada pelat & paku keling.
3. **Roughness Map (`roughnessMap`)** — Kontras pantulan pelat mengilap vs celah sambungan matte.
4. **Ambient Occlusion (`aoMap`)** — Peta bayangan celah (`uv1`/`uv2`) pada pesawat, dek, & inti pusaran.
5. **HDRI Sky (`PMREMGenerator`)** — Langit nebula ekuirektangular HDR yang memantul pada logam PBR.
6. **Soft Shadow (`PCFSoftShadowMap`)** — Bayangan lembut real-time di atas dek bawah.
7. **Translucency (`MeshPhysicalMaterial`)** — Transmisi kaca fisik (`transmission` + `ior` + `clearcoat`) pada kokpit, perisai, halo gravitasi, & kristal item.
8. **Screen-Space Reflection (`Reflector`)** — Pantulan lantai *screen-space* real-time di bawah grid.
9. **Particles** — Sistem 450 partikel aditif untuk thruster ganda, ledakan senjata, & pusaran akresi.
10. **Bloom (`UnrealBloomPass`)** — Pendaran neon HDR pada laser, thruster, & cincin pusaran.
11. **Motion Blur (`AfterimagePass`)** — Jejak gerak sinematik yang menguat saat perisai aktif.
12. **Colour Grade (`ShaderPass` + `ACESFilmicToneMapping`)** — *Split-toning* (*Cyber-Teal* / *Violet-Noir*), kurva kontras S, & sakelar **`FX: Ultra PBR / Fast 60FPS`**.

## Senjata, Item & Modifikasi
- **3 Senjata (`[1]`, `[2]`, `[3]`, Klik Kiri / Auto-Fire `[Q]`):** *Twin Plasma*, *Rail Piercer*, dan *Nova EMP*.
- **4 Item Power-Up:** *Scrap Core*, *Weapon Overdrive*, *Shield Cell*, dan *Chrono-Slow 2X*.
- **Hangar Modifikasi Permanen:** Upgrade *Weapon Core*, *Shield Capacitor*, *Vector Thrusters*, serta 3 bodi pesawat (*Interceptor*, *Valkyrie Twin*, *Phantom Delta*).
