# Mandrake — Release Pace & Roadmap

[← Back to README](../README.md) · [Changelog](CHANGELOG.md) · [Open issues](https://github.com/Oliv3rmoon/Mandrake/issues)

<p align="center">
  <img src="media/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

## Official Release Pace

Mandrake (`PPSA98510`) launches as **Wave 3: VNs & Classics** of the 4-wave **Project Quicksilver** rollout, then runs on the **Monthly Utility & Emulator** lane (**Week 3** of the 4-week rotating drop calendar):

| Wave / Cycle | Apps Shipping | Status / Focus |
| :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0**, **Physalis 2.0**, **Petunia 1.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne** + **Mandrake 2.0: Sovereign** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |
| **Ongoing — Week 3 (Monthly)** | **Nightshade 2** *(minor)* + **Mandrake** + **Datura** | Monthly PS1 core updates, shader/pacing polish & DiscDaemon fixes |

- **24–48h Emergency Hotfixes:** Out-of-band anytime for crashes, Rest Mode failures, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access (3–5 days early):** Verified `nightly` Discord Insiders receive builds at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** alongside complete GPL-3.0 Corresponding Source.
- **Public Distribution:** Mandrake `v2.0.0`+ ships publicly **1-click inside Solanum** via `https://nightly-store.nightly-ps5.workers.dev` (SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 source at `/v1/source/mandrake/<tag>/`).

---

## Mandrake 2.0: Sovereign Verification & Upcoming Focus

- **Shipped for Physical PS5 Confirmation (Host/SDK Verified in `v2.0.0`):**
  - Dual-core SwanStation + Beetle PSX parity with CRT/NTSC/LCD shaders, AMD FSR 3 frame generation, and `120 Hz` / BFI pacing (`NS2-MK-...` Preset Codes).
  - Hardened PS5 self-updater, NightMount 2.0 X-Ray telemetry & proactive cooling, `MkPowerLifecycle` Rest Mode quiesce, BIOS Setup Doctor, DualSense battery HUD + live tester + 7 adaptive trigger presets, paired LAN phone companion, and one-click redacted diagnostics export.
- **Upcoming Monthly Milestones (`2.0.x`):**
  - Real-PS5 tuning from Insider logs (`SwanStationPS5.log` & `update-last.log`), especially around 120 Hz / BFI display pacing, USB CD DiscDaemon reliability, and Beetle PSX game-specific regressions.
  - Keep clean upstream alignment with `darkxex/SwanStationPS5`, `libretro/swanstation`, and `libretro/beetle-psx-libretro`.
