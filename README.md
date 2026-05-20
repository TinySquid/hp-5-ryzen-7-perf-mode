# HP OmniBook 5 – Ryzen 7 8840U Performance Mode

> **Tested on:** CachyOS Linux  
> Kernel 7.0.9-1-cachyos (64-bit) · Graphics Platform: Wayland  
> **CPU:** 16 × AMD Ryzen 7 8840U w/ Radeon 780M Graphics  
> **RAM:** 16 GiB (14.9 GiB usable)  
> **GPU:** AMD Radeon 780M Graphics  
> **Laptop:** HP OmniBook 5 16-bc1xxx

A simple script to unlock sustained performance on the HP OmniBook 5 Ryzen 7
8840U by raising SoC power limits via [`ryzenadj`](https://github.com/flygoat/ryzenadj). Sadly HP has locked the ability to undervolt so there is a lot more performance on the table that we can't access (another win for garbage anti-consumer companies).

## Prerequisites

1. You need [ryzenadj](https://github.com/flygoat/ryzenadj) installed on your system.
2. Make sure ryzen-perf is executable (chmod +x).

## Usage

```bash
sudo ./ryzen-perf
```

The script applies the following power-limit configuration:

| Parameter       | Value |
| --------------- | ----- |
| Stapm Limit     | 35000 |
| Fast Limit      | 35000 |
| Slow Limit      | 35000 |
| APU Skin Temp   | 65    |
| dGPU Skin Temp  | 65    |
| Tclt Temp       | 95    |
| Max Performance | true  |

I went from 30-45 FPS avg, with performance mode on, playing Dyson Sphere Program to 50-60 FPS sustained and under 85C tclt with this script.

## Notes

- Run this before running a game. I noticed that the changes don't stay applied through sleep / restarts / resume but for my use case this is fine and could easily be changed to run at startup / etc if you really wanted it to.
- Monitor temperatures and power draw with your tool of choice (I use `watch -n 1 sensors`).
  - If you see instability / throttling, lower the limits.
- [ryzenadj](https://github.com/flygoat/ryzenadj) – AMD Ryzen power management adjustment tool.
- [Ryzen SMU debugging](https://github.com/leogx9r/ryzen_smu) – Low-level SMU access on Linux (required by ryzenadj).
