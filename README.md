# NAK MUAY (นักมวย) — Sifu-Inspired Thai Muay Boran Action Prototype

Built with **Godot 4.7.2 (Forward+ / OpenGL 3.3 Compatibility / Jolt Physics)** and **Blender 5.3.1**.

## Downloads

| File | Description |
| :--- | :--- |
| **`NakMuay_Windows_EXE.zip`** | Ready-to-play Windows 64-bit build (`NakMuay.exe`, `Play_NoGPU_LowEnd.bat`, `NakMuay.pck`, and `HOW_TO_PLAY.txt`). |
| **`NakMuay_Source.zip`** | Complete Godot 4.7.2 source project, custom Forward+ & Compatibility shaders, Blender `.blend`/`.glb` assets, scripts, and 21 automated regression tests. |

## How to Run (Dedicated GPU & No-GPU / Low-End PCs)

Extract **`NakMuay_Windows_EXE.zip`** to any folder, then:
- **PC with GTX / RTX / RX GPU**: Double-click **`NakMuay.exe`** (Forward+ D3D12).
- **Low-End PC / Laptop with NO Dedicated GPU** (*Intel HD, Intel UHD, Iris Xe, AMD Ryzen iGPU*): Double-click **`Play_NoGPU_LowEnd.bat`** — launches in **OpenGL 3.3 Compatibility Mode** (~100 MB VRAM, 2×–3× higher FPS with wet puddles, lighting & rain intact!).

## Highlights

- **Low-End PC Optimized (`v1.2`)**: Includes one-click `Play_NoGPU_LowEnd.bat` (OpenGL 3.3 Compatibility Mode), single-mesh merged Blender props (`5,637 → 498` draw calls in Stage 1), texture-accelerated wet puddle shader, distance culling, off-district enemy hibernation, and **Options → Video** controls (**3D Render Scale 70% / 85% / 100%**, **Shadows Low–Ultra**, **Wet Reflections SSR Off/Low/High**, **Half-Res SSAO**, **FXAA**).
- **Rainy Night Main Menu & Rainy Thai Safehouse Lobby**: Live 3D monsoon rain, rain-streaked teak windows, Muay Thai heavy bag, wooden dummy, Detective Board, and Sacred Takrut Shrine.
- **Stage 1 — Thai Night Market (`ตลาดราตรี`)**: 5 rain-slicked Bangkok districts with wet puddle reflections, volumetric light shafts, neon signage, steaming noodle carts, Tuk-Tuks, Blood-Crimson Lantern Corridor, and the **Kru Muay Master** 2-phase Boss Sanctuary.
- **Sifu-Inspired Muay Boran Combat**: Light/Heavy combo routes, Perfect Parry rewards & Hard-Attack stuns, Directional Avoid counters, Dash-Dodge & Sprint, Focus Mode, Clinch Knee & Rebound follow-ups, cinematic finishers, and Boss Phase II Unblockable Clinch Grab.

## Controls

- **Move / Camera**: `WASD` + `Mouse`
- **Light / Heavy Combo**: `Left Click` / `Right Click`
- **Parry / Avoid**: Tap `Space` to Deflect/Parry · Hold `Space` + `WASD` to Avoid
- **Dash / Run**: Tap `Shift` to Dash · Hold `Shift` to Run (outside combat)
- **Stun Push Kick**: `Ctrl`
- **Interact / Punish**: `E`
- **Takedown / Focus**: Tap `F` for Takedown · Hold `F` for Focus Mode
- **Lobby / Test Club / HUD / Pause**: `0` (Safehouse) · `9` (The Club) · `H` (Guides) · `Esc` (Pause/Options)
