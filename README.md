# invisibleacropolis-ops

Systems engineering, custom embedded Linux OS & audio DSP, Android terminal apps, real-time graphics workstations, and local-first AI tooling.

### Quick Jump — Filter Repositories by Category
[`MPC / Z_OS (9)`](https://github.com/invisibleacropolis-ops?tab=repositories&q=topic%3Acat-mpc-zos) ·
[`Audio DSP & Synths (7)`](https://github.com/invisibleacropolis-ops?tab=repositories&q=topic%3Acat-audio-dsp) ·
[`Android & BlockGUI (4)`](https://github.com/invisibleacropolis-ops?tab=repositories&q=topic%3Acat-android-blockgui) ·
[`GUI Labs & Media (6)`](https://github.com/invisibleacropolis-ops?tab=repositories&q=topic%3Acat-visual-media) ·
[`AI Agents & OCR (5)`](https://github.com/invisibleacropolis-ops?tab=repositories&q=topic%3Acat-ai-tools) ·
[`Web, Games & Utils (5)`](https://github.com/invisibleacropolis-ops?tab=repositories&q=topic%3Acat-web-games-utils) ·
[`Star Lists`](https://github.com/invisibleacropolis-ops?tab=stars) ·
[`Full Index`](https://github.com/invisibleacropolis-ops/INDEX)

---

<details open>
<summary><strong>1. MPC One Gen 2 / Z_OS Ecosystem (9)</strong> — <em>Custom Rust OS, synths, sampler, sequencer & bootloader</em></summary>

| Repository | Access | Stack | Overview |
| --- | --- | --- | --- |
| [**Z_OS**](https://github.com/invisibleacropolis-ops/Z_OS) | Private | Rust | Custom operating system for the Akai MPC One G2 |
| [**MPC-BTLDR**](https://github.com/invisibleacropolis-ops/MPC-BTLDR) | Public | Rust | Custom Linux OS engineering docs, GPL/SDK sources & removable-media boot scripts (RK3588S2) |
| [**MPC-GUI**](https://github.com/invisibleacropolis-ops/MPC-GUI) | Private | Rust | GUI core of the MPC OS: renderer, page frame, touch, refresh & presentation |
| [**MPC-SEQ**](https://github.com/invisibleacropolis-ops/MPC-SEQ) | Private | Rust | Sequencer module and OS master clock for Z_OS |
| [**MPC-HARM**](https://github.com/invisibleacropolis-ops/MPC-HARM) | Private | Rust | HARM sampler core for the custom Rust OS |
| [**HARMrust**](https://github.com/invisibleacropolis-ops/HARMrust) | Private | Rust | Native Rust HARM audio codec and live performance DSP for ARM64 Linux / MPC One G2 |
| [**MPC-MUT**](https://github.com/invisibleacropolis-ops/MPC-MUT) | Private | Rust | Dual-layer Plaits synthesizer for Z_OS with Fusion, Prism & Vector editors |
| [**MPC-SHORT**](https://github.com/invisibleacropolis-ops/MPC-SHORT) | Private | Rust | Offline neural codec circuit bender with DAC, EnCodec, MPC-GUI & PROTOSS |
| [**MPC-AI**](https://github.com/invisibleacropolis-ops/MPC-AI) | Private | Rust | Rust RAVE resynthesis instrument with MPC-GUI & PROTOSS integration |

</details>

<details open>
<summary><strong>2. Audio DSP, Synthesizers & Hardware Firmware (7)</strong> — <em>SID, HARM, DAWs, players & groovebox firmware</em></summary>

| Repository | Access | Stack | Overview |
| --- | --- | --- | --- |
| [**SIDVic_PC**](https://github.com/invisibleacropolis-ops/SIDVic_PC) | Public | Rust | Circuit-level MOS 6581/8580 C64 SID synthesizer, 8-chip stereo rack & 16-bit pixel-art console |
| [**HARM**](https://github.com/invisibleacropolis-ops/HARM) | Private | C | Audio engine module (format, encoder, stretch, air) |
| [**SILO**](https://github.com/invisibleacropolis-ops/SILO) | Private | Rust | Pro-audio suite for Windows in pure Rust (RECON browser, SCALPEL editor, WASAPI/ASIO) |
| [**RustAMP**](https://github.com/invisibleacropolis-ops/RustAMP) | Private | Rust | WinAmp-style media player in Rust rendered like a 16-bit console (Mode 7, parallax, HDMA FX) |
| [**BRR-OS**](https://github.com/invisibleacropolis-ops/BRR-OS) | Private | C | Custom groovebox firmware for the M-Vave SMK-37 Pro |
| [**StemALT**](https://github.com/invisibleacropolis-ops/StemALT) | Public | Python | GUI platform for separating musical tracks into individual stem mix files |
| [**VoxRox**](https://github.com/invisibleacropolis-ops/VoxRox) | Public | TypeScript | Multi-voice TTS narration platform with a pixel-RPG interface built on OmniVoice |

</details>

<details open>
<summary><strong>3. Android & BlockGUI Ecosystem (4)</strong> — <em>Terminal-grade Android GUI framework & native apps</em></summary>

| Repository | Access | Stack | Overview |
| --- | --- | --- | --- |
| [**BlockGUI**](https://github.com/invisibleacropolis-ops/BlockGUI) | Private | Java | Independent Android terminal-grade Appearance & Surface GUI framework |
| [**field-files**](https://github.com/invisibleacropolis-ops/field-files) | Private | Java | FIELD FILES — native Android file manager built on BlockGUI |
| [**APLR**](https://github.com/invisibleacropolis-ops/APLR) | Private | Java | Native Android VLC-grade media player built on BlockGUI & LibVLC |
| [**FFMPortal**](https://github.com/invisibleacropolis-ops/FFMPortal) | Private | Java | Local Android video workspace and Pi FFmpeg editing extension |

</details>

<details open>
<summary><strong>4. GUI Labs, Graphics & Media Workstations (6)</strong> — <em>Pixel VFX, WebGPU, FFmpeg & SVG tooling</em></summary>

| Repository | Access | Stack | Overview |
| --- | --- | --- | --- |
| [**DMGUI**](https://github.com/invisibleacropolis-ops/DMGUI) | Private | TypeScript | Dark Magic GUI Lab: real-time self-drawing gothic/pixel-art VFX & JUCE plugin UI workbench |
| [**VAVEGUI**](https://github.com/invisibleacropolis-ops/VAVEGUI) | Private | TypeScript | FM-1 display authoring and SMK-37 Pro firmware GUI workbench based on DMGUI |
| [**AVTR**](https://github.com/invisibleacropolis-ops/AVTR) | Private | JavaScript | Modular WebGPU 3D neural VTuber rigging & emotion-driven character studio |
| [**GifVision_WebUI**](https://github.com/invisibleacropolis-ops/GifVision_WebUI) | Public | Python | Local-first FFmpeg workstation for layered video-to-GIF composition |
| [**GifVision_releaseVERSION**](https://github.com/invisibleacropolis-ops/GifVision_releaseVERSION) | Private | Kotlin | GifVision native Kotlin release build and engineering guide |
| [**NuVector**](https://github.com/invisibleacropolis-ops/NuVector) | Public | TypeScript | GUI platform for analyzing images and rasterizing into SVG vector files |

</details>

<details open>
<summary><strong>5. AI Agents, OCR & Automation Tools (5)</strong> — <em>MCP hubs, local OCR, session recording & trading</em></summary>

| Repository | Access | Stack | Overview |
| --- | --- | --- | --- |
| [**AgentSpace**](https://github.com/invisibleacropolis-ops/AgentSpace) | Private | Rust | MCP-controlled multi-agent meeting room hub with ID cards, SQLite/JSONL & live Web UI |
| [**FlightRecorder**](https://github.com/invisibleacropolis-ops/FlightRecorder) | Public | Rust | Local time-addressable video evidence for Codex computer-use sessions on Windows |
| [**NuDocPars**](https://github.com/invisibleacropolis-ops/NuDocPars) | Public | TypeScript | PDF-to-Markdown cognitive knowledge base with local OCR (`llama.cpp`) & deterministic search |
| [**LiveText**](https://github.com/invisibleacropolis-ops/LiveText) | Public | Python | Windows desktop OCR snipping utility |
| [**RHDesk**](https://github.com/invisibleacropolis-ops/RHDesk) | Private | PLpgSQL | Single source of truth desk for agentic trading on Robinhood |

</details>

<details open>
<summary><strong>6. Web Portals, Games & Hardware Utilities (5)</strong> — <em>Pages, 3D engines & laptop EC tools</em></summary>

| Repository | Access | Stack | Overview |
| --- | --- | --- | --- |
| [**invisibleacropolis-ops.github.io**](https://github.com/invisibleacropolis-ops/invisibleacropolis-ops.github.io) | Public | JavaScript | Root GitHub Pages domain |
| [**InvisibleSupport**](https://github.com/invisibleacropolis-ops/InvisibleSupport) | Public | JavaScript | Static GitHub Pages upload portal and personal image host backed by Supabase |
| [**BabTBS**](https://github.com/invisibleacropolis-ops/BabTBS) | Private | JavaScript | Babylon.js 3D turn-based tactical RPG combat engine (FFT/XCOM-inspired) |
| [**I-Ching-Dev_space**](https://github.com/invisibleacropolis-ops/I-Ching-Dev_space) | Private | GDScript | Interactive I-Ching hexagram application and 3D shader dev workspace in Godot |
| [**FANZONE**](https://github.com/invisibleacropolis-ops/FANZONE) | Private | C++ | MSI Vector 16 HX tray app: EC fan/performance profiles, custom curves & temp monitor |

</details>
