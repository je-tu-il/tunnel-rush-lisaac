# Tunnel Rush 3D — Lisaac Ω

A fast-paced 3D neon tunnel arcade game written in **Lisaac Ω** (`lisaac.exe` v0.7 Ω).  
Dodge incoming asteroids, collect gold coins, and survive as long as possible as the tunnel accelerates!

## Features

- **3D Perspective Tunnel**: Neon octagonal rings rushing toward the camera with dynamic depth fading.
- **Smooth Controls**: Steer your ship with the **mouse** or **arrow keys** (`←` `→` `↑` `↓`).
- **Frame-Rate Independent**: Delta-time (`Time.gettimeofday`) physics so game speed stays constant regardless of mouse movement or FPS.
- **Detailed Visuals**:
  - Textured rocky asteroids with craters.
  - Detailed gold coins with embossed rims.
  - Clean HUD with coin counter, trophy record, and 3 heart shields.
- **Dynamic Difficulty**: Starts at a comfortable pace and accelerates as you collect more coins.

## Controls

| Input | Action |
|---|---|
| **Mouse** | Steer the ship smoothly |
| **Arrow Keys** | Move ship (`L`, `R`, `U`, `D`) |
| **Space** | Restart after Game Over |
| **Q** | Quit |

## Build & Run

From the `Lisaac/` directory:

```powershell
.\bin\lisaac.exe games\tunnel_rush\tunnel_rush.li -boost -q
.\games\tunnel_rush\tunnel_rush.exe
```

## Project Structure

- `tunnel_rush.li` — Complete game source code in Lisaac Ω.
