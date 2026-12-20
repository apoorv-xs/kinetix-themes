# Kinetix Shader & Optical Themes

Pure-native Antigravity App (`v2.42.0+`) and Antigravity CLI (`v1.6.1+`) theme pack by [Apoorv A S](https://apoorv.qzz.io). Zero hacks, zero external network fetches, WCAG AA (`>= 4.5:1`) readability, and GPU-composited motion that honors `prefers-reduced-motion`.

## Quick Install

### macOS / Linux (App)
```bash
git clone https://github.com/apoorv-xs/kinetix-themes.git ~/.gemini/config/plugins/kinetix-themes
```

### Windows PowerShell (App)
```powershell
git clone https://github.com/apoorv-xs/kinetix-themes.git "$env:USERPROFILE\.gemini\config\plugins\kinetix-themes"
```

### Antigravity CLI (1-Command Import)
```text
/theme import https://github.com/apoorv-xs/kinetix-themes/blob/main/cli-themes/obsidian-caustics.json
/theme import https://github.com/apoorv-xs/kinetix-themes/blob/main/cli-themes/optical-grid-dark.json
/theme import https://github.com/apoorv-xs/kinetix-themes/blob/main/cli-themes/optical-grid-light.json
/theme import https://github.com/apoorv-xs/kinetix-themes/blob/main/cli-themes/monsoon-crt.json
```

After installing the App plugin, open **Settings > Appearance > Preset** (or type `/theme`) and select **Obsidian Caustics**, **Optical Grid** (Dark/Light), or **Monsoon CRT**.

## Presets

| Theme | Mode | Home Wallpaper | Chat Wallpaper | Assets |
|---|---|---|---|---|
| **Obsidian Caustics** | Dark | Animated WebP optical caustics (`-loop 0`) | Same at `opacity: 0.24` | `obsidian-caustics-home.webp` (`647.7 KiB`) |
| **Optical Grid** | Dark | Matte anodized hairline SVG | Same at `opacity: 0.34` | `optical-grid-dark.svg` (`2.9 KiB`) |
| **Optical Grid** | Light | Warm drafting-paper hairline SVG | Same at `opacity: 0.36` | `optical-grid-light.svg` (`2.5 KiB`) |
| **Monsoon CRT** | Dark | 16-bit Kerala monsoon rooftop (`rendering: "pixelated"`) | Same at `opacity: 0.22` | `monsoon-crt.svg` (`30.1 KiB`) |

<details>
<summary>Engineering Note: GLSL-Style Dither & Animated WebP Pipeline</summary>

- **Seamless periodic loop:** `obsidian-caustics-home.webp` renders 75 frames (`5.0s` at `15 fps`) with `2π` phase-wrapped domain-warped optical interference ridges and chromatic dispersion.
- **Anti-banding dither:** Triangular PDF dither (`±1/255`) is applied before 8-bit quantization to prevent dark-gradient stepping on obsidian tones.
- **Zero-lag compression:** Encoded with `ffmpeg -c:v libwebp_anim -lossless 0 -q:v 75 -compression_level 6 -loop 0 -an` (strictly under the `4 MiB` Antigravity limit).
- **SVG performance:** All animated SVGs animate only `transform` and `opacity`, avoid full-viewport `feGaussianBlur` / `feTurbulence` repaints, and include `@media (prefers-reduced-motion: reduce)`.

</details>

## License

MIT © Apoorv A S
