# Awesome Skydive Alternatives 🪂

**Every open-source alternative to OpenAI Skydive, compared in one place.**

OpenAI's [Skydive](https://openai.com/index/meet-skydive/) (announced 14 December 2026) is a real-time computer-use interface inside ChatGPT for macOS: it streams your screen and voice, clicks and types while you talk, annotates what it sees, pauses before sensitive actions, and hands control back the moment you interrupt. It is closed-source, macOS-only, and limited to paid plans (with regional restrictions).

Within 48 hours, dozens of open-source alternatives appeared. This page lists and compares them — platforms, models, local/offline support, install route, safety controls and maturity — so you can pick one without opening 50 tabs.

> Independent list. Not affiliated with OpenAI. “Skydive” is used only to identify the product these projects respond to. Star counts checked 16 December 2026 and move fast; speed/latency numbers are developer claims measured on different hardware, not independent benchmarks.

## In plain words

**The problem.** Skydive looks like the future — talk, and your computer does it — but it only runs on a Mac, inside a paid ChatGPT plan, and not everywhere.

**Why it matters.** The idea is too good to stay locked to one platform and one subscription. Windows and Linux users, and anyone who wants a local model for privacy, need another route.

**What this page does.** It collects the open-source alternatives that appeared after the announcement, compares the serious ones side by side with screenshots and logos, and keeps a full index of the long tail.

**Who it is for.** Anyone choosing a voice-and-screen desktop agent today, and developers deciding which project to contribute to before the field consolidates.

## Quick picks

- **Most popular / reference clone:** [Freefall](https://github.com/walidboulanouar/freefall) (macOS)
- **Best cross-platform:** [Opensky](https://github.com/saadkamal/opensky) (macOS, Windows, Linux, signed installers)
- **Fully local / privacy:** [localdive](https://github.com/EschatiaLabs/localdive)
- **Smallest & fastest claim:** [DeskDive](https://github.com/lymvista/DeskDive) (16 MB Rust binary)
- **For developers with coding agents:** [iCode Dive](https://github.com/icodehq/icode-dive) or [Nexting OpenSkydive](https://github.com/Nexting-ai/open-skydive)
- **Linux / Wayland:** [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) or [BOT-HARI Opendive](https://github.com/BOT-HARI-01/opendive)
- **Try without installing:** [UllrAI OpenSkydive browser demo](https://openskydive.run/demo/)

## The serious contenders, compared

| Project | Stars | Platforms | Models | Local / offline | Install | Safety & control | Best for |
|---|---:|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-logo-light.png" width="72" alt="Freefall logo"><br>[Freefall](https://github.com/walidboulanouar/freefall) | 15,735 | macOS 14+ | Any model: Claude, Gemini, OpenAI, local | Partial (model-dependent) | macOS app download | Approval gates, interrupt, what-leaves-your-computer docs, MCP | Most popular; the reference clone |
| <img src="https://raw.githubusercontent.com/Anil-matcha/open-skydive/main/assets/openskydive-logo-light.png" width="72" alt="open-skydive (Anil Matcha) logo"><br>[open-skydive (Anil Matcha)](https://github.com/Anil-matcha/open-skydive) | 3,757 | macOS | Claude, Gemini, OpenAI, DeepSeek, OpenRouter, Ollama | Yes, with Ollama | Install script | Safety section, MCP | Model choice on Mac. Note: repo created 2023, repurposed — stars predate Skydive |
| <img src="https://raw.githubusercontent.com/saadkamal/opensky/main/docs/banner.png" width="72" alt="Opensky logo"><br>[Opensky](https://github.com/saadkamal/opensky) | 1,917 | macOS, Windows, Linux | ChatGPT/Codex, Gemini Live, OpenAI Realtime, OpenRouter | Yes: Ollama + Whisper offline | Signed installers | Interrupt, local commands | Best cross-platform all-rounder |
| <img src="https://raw.githubusercontent.com/milind-soni/tiptour-macos/main/docs/voice.png" width="72" alt="TipTour logo"><br>[TipTour](https://github.com/milind-soni/tiptour-macos) | 770 | macOS | Voice panel (see repo) | Partial | DMG download | Stop/Escape, privacy docs | Simple voice pointer + actions |
| <img src="https://raw.githubusercontent.com/lymvista/DeskDive/main/assets/deskdive-logo-light.png" width="72" alt="DeskDive logo"><br>[DeskDive](https://github.com/lymvista/DeskDive) | 589 | Linux, Windows, macOS | DeepSeek, Gemini Live, Ollama, any model | Yes, with Ollama | 16 MB Rust binary | stdio MCP, measured benchmarks | Smallest/fastest claim (<6 ms capture, developer-measured) |
| <img src="https://raw.githubusercontent.com/icodehq/icode-dive/master/assets/branding/banner.png" width="72" alt="iCode Dive logo"><br>[iCode Dive](https://github.com/icodehq/icode-dive) | 493 | macOS, Windows, Linux | Voice layer for Claude Code, Codex, Gemini CLI, Cursor, Copilot, Windsurf, Cline, Amp, Qwen Code, Goose, OpenCode, Pi | Local-first | Cross-platform app | No telemetry claim, privacy by default | Developers: one voice for desktop + coding agents |
| <img src="https://raw.githubusercontent.com/EschatiaLabs/localdive/main/docs/brand/png/localdive-banner.png" width="72" alt="localdive logo"><br>[localdive](https://github.com/EschatiaLabs/localdive) | 275 | macOS, Windows, Linux | Fully local stack: decision model, Deixis clicker, local STT/TTS, local LLM | Yes — fully local | pip/npm | Safety + privacy docs, modular (use only the clicker) | Privacy: nothing leaves the machine |
| <img src="https://raw.githubusercontent.com/Valen-Team/open-skydive/main/docs/media/wordmark.svg" width="72" alt="Open Skydive (Valen) logo"><br>[Open Skydive (Valen)](https://github.com/Valen-Team/open-skydive) | 146 | macOS, Windows, Linux | Local ASR + OCR, model-agnostic | Partial | Downloads / releases | Click approval, annotation | Steer + annotate with approval |
| [OpenSkydive (Steelman Labs)](https://github.com/Steelman-Labs/open-skydive) | 135 | macOS (Apple Silicon) | Any OpenAI-compatible Responses endpoint + Dexter-1 0.8B VLA for clicks | Local speech (MLX) | Build from source (uv) | Approvals on irreversible actions, Esc×2 interrupt, agent questions | No $200 subscription; concurrent execution |
| <img src="https://raw.githubusercontent.com/zicojiao/opendive/main/Resources/OpenDiveIcon.png" width="72" alt="OpenDive (zicojiao) logo"><br>[OpenDive (zicojiao)](https://github.com/zicojiao/opendive) | 133 | macOS | Gemini Live | No (cloud model) | Build / quick start | On-screen companion, status pill, captions; privacy docs | Native Mac + Gemini Live |
| [airglide](https://github.com/castor639/airglide) | 123 | macOS (menu bar) | Cloud, local or own endpoint | Model-dependent | Native Mac app | Parallel assistants (up to 3), unsent drafts | Talk, it answers out loud and draws on screen |
| <img src="https://raw.githubusercontent.com/TianyuCodings/NanoSkydive/main/assets/promo.gif" width="120" alt="NanoSkydive demo"><br>[NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | 111 | macOS, Linux | Any vision model, OpenAI-compatible endpoint | Headless browser/robot envs | Clone + uv | ~900 lines of core Python, readable loop | Tiny readable implementation; desktop + browser + robot |
| <img src="https://raw.githubusercontent.com/colonelpanic8/freefall/main/src/brand/wordmark.svg" width="72" alt="Freefall (colonelpanic8) logo"><br>[Freefall (colonelpanic8)](https://github.com/colonelpanic8/freefall) | 85 | Linux (Wayland/X11), Windows, Android | Unofficial Skydive client: Rust/Kotlin/WebRTC | Client, not local model | Releases | Draw click-through hints, real-time control | Linux/Android route to Skydive itself |
| <img src="https://raw.githubusercontent.com/MiG-NJU/MiniSkydive/main/assets/banner.png" width="120" alt="MiniSkydive banner"><br>[MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | 67 | macOS 14+ | OpenAI-compatible API | MCP plugin + skill | .dmg release | MCP server plugin, universal skill | Research-team exploration (NJU), demo videos |
| <img src="https://raw.githubusercontent.com/nafisfaysal/OpenSkydive/main/docs/visuals/canopy-light.jpg" width="72" alt="OpenSkydive (nafisfaysal) logo"><br>[OpenSkydive (nafisfaysal)](https://github.com/nafisfaysal/OpenSkydive) | 66 | macOS | Apple Intelligence, Qwen, Ollama, OpenAI, Claude, Gemini | Yes, local options | Build with Xcode | Guide circles, previews | Native Swift, local-first Mac |
| <img src="https://raw.githubusercontent.com/zqkra/cloudglide/main/assets/screenshots/island-settings-morph.png" width="180" alt="Cloudglide on macOS"><br>[Cloudglide](https://github.com/zqkra/cloudglide) | 53 | macOS (Apple Silicon) | Model-agnostic; uses subscriptions you already pay for | On-device speech recognition | Native app / build Swift 6 + Metal | Connect-an-agent model, shortcuts | Native Swift 6 + Metal polish |
| <img src="https://raw.githubusercontent.com/Abhishek764/opensky/main/docs/assets/logo.svg" width="72" alt="OpenSky (Abhishek) logo"><br>[OpenSky (Abhishek)](https://github.com/Abhishek764/opensky) | 39 | Windows, macOS, Linux | Multiple providers (see repo) | Partial | Download / source (Python) | Safety docs, draws on screen | Python cross-platform |
| <img src="https://raw.githubusercontent.com/BOT-HARI-01/opendive/main/docs/demo/opendive-demo.jpg" width="72" alt="Opendive (BOT-HARI) logo"><br>[Opendive (BOT-HARI)](https://github.com/BOT-HARI-01/opendive) | 31 | Linux (GNOME Wayland validated); macOS/Windows experimental | Gemini Live, OpenAI Realtime, OpenRouter, local Whisper | Partial | Electron pre-release | Visible beacon cursor, safety controls | Wayland-native validated backend |
| <img src="https://raw.githubusercontent.com/ThinkFlowLab/openSkydive/main/brand/banner.svg" width="72" alt="openSkydive (ThinkFlowLab) logo"><br>[openSkydive (ThinkFlowLab)](https://github.com/ThinkFlowLab/openSkydive) | 26 | macOS, Windows, Linux (X11) | Any model | Private mode | Installers via CI | Modes, shortcuts, MCP | MCP + private mode |
| <img src="https://raw.githubusercontent.com/carbongotfound/altitude/main/docs/media/altitude-demo.gif" width="120" alt="Altitude demo"><br>[Altitude](https://github.com/carbongotfound/altitude) | 26 | macOS 14+ (universal) | Claude Code / Codex CLI subscription, Ollama/LM Studio/MLX local, hosted APIs | Local-first; Whisper + Kokoro on-device | Homebrew cask | Own cursor, arrows/checklists overlay, ⌥Space | Uses your coding-agent subscription, no API key |
| <img src="https://raw.githubusercontent.com/Rikinshah787/open-skydive/main/docs/hero.png" width="72" alt="open-skydive (Rust) logo"><br>[open-skydive (Rust)](https://github.com/Rikinshah787/open-skydive) | 23 | macOS 12.3+ | Gemini Live, OpenAI Realtime, Ollama, Claude, Qwen-VL, Hermes | Yes, with Ollama | Build with Cargo | 42 ms on-device reflexes (developer claim), skills + MCP | Rust speed + skills/MCP |
| <img src="https://raw.githubusercontent.com/Nexting-ai/open-skydive/main/docs/openskydive.png" width="72" alt="OpenSkydive (Nexting) logo"><br>[OpenSkydive (Nexting)](https://github.com/Nexting-ai/open-skydive) | 22 | macOS 14+ | Harness for Codex / Claude Code; MCP/ACP agents | On-device speech + OCR | Build from source (Swift) | Preview/approve clicks, interrupt | Bring your own agent |
| <img src="https://raw.githubusercontent.com/UllrAI/OpenSkydive/main/docs/assets/openskydive.webp" width="72" alt="OpenSkydive (UllrAI) logo"><br>[OpenSkydive (UllrAI)](https://github.com/UllrAI/OpenSkydive) | 13 | macOS 14+ Apple Silicon | OpenRouter; on-device speech | Browser demo fully offline | Mac preview (ad-hoc signed, not notarized) | Exclude apps from capture, guidance without clicking | Try it in the browser first |

## Screenshots & demos

| Freefall | Opensky | Cloudglide |
|---|---|---|
| <img src="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-hook-talk-small.gif" height="210" alt="Freefall demo"> | <img src="https://raw.githubusercontent.com/saadkamal/opensky/main/docs/demo/opensky.gif" height="210" alt="Opensky demo"> | <img src="https://raw.githubusercontent.com/zqkra/cloudglide/main/assets/screenshots/island-settings-morph.png" height="210" alt="Cloudglide on macOS"> |

| DeskDive | iCode Dive | localdive |
|---|---|---|
| <img src="https://raw.githubusercontent.com/lymvista/DeskDive/main/assets/deskdive-demo.gif" height="210" alt="DeskDive live capture demo"> | <img src="https://raw.githubusercontent.com/icodehq/icode-dive/master/assets/branding/banner.png" height="210" alt="iCode Dive banner"> | <img src="https://raw.githubusercontent.com/EschatiaLabs/localdive/main/docs/brand/png/localdive-banner.png" height="210" alt="localdive banner"> |

| OpenSkydive (nafisfaysal) | Opendive (BOT-HARI) | OpenSkydive (UllrAI) |
|---|---|---|
| <img src="https://raw.githubusercontent.com/nafisfaysal/OpenSkydive/main/docs/visuals/canopy-light.jpg" height="210" alt="OpenSkydive canopy"> | <img src="https://raw.githubusercontent.com/BOT-HARI-01/opendive/main/docs/demo/opendive-demo.jpg" height="210" alt="Opendive demo"> | <img src="https://raw.githubusercontent.com/UllrAI/OpenSkydive/main/docs/assets/guide.webp" height="210" alt="UllrAI OpenSkydive guide"> |

Images are hotlinked from each project's own repository and remain © their authors; see each repo for license terms.

## How to choose

1. **Platform first.** macOS has the deepest field. On Windows/Linux, start with Opensky, DeskDive, iCode Dive or localdive; on Wayland, colonelpanic8/freefall and BOT-HARI Opendive are the native routes.
2. **Cloud speed vs local privacy.** Gemini Live / OpenAI Realtime projects feel closest to Skydive's streaming speed but send screen + voice to a provider. Fully local stacks (localdive, Ollama modes) keep everything on-device and are slower and more hardware-dependent.
3. **Install route.** Signed installers (Opensky, Freefall, TipTour) vs build-from-source (most Swift/Rust projects). Check notarization before granting screen-recording and accessibility permissions to anything.
4. **Safety controls.** Look for approval before sensitive actions, a visible cursor/annotation of what the agent sees, instant interrupt (mouse nudge, Esc, Stop), and a written “what leaves your computer” section. Every project above documents at least part of this; read it before first run.
5. **Maturity.** Most of these projects are days old. Stars measure attention, not reliability — check recent commits, issues, and whether releases exist.

## Full index

Every repository found under the [`skydive-alternative`](https://github.com/topics/skydive-alternative) and [`openai-skydive`](https://github.com/topics/openai-skydive) topics, plus search results for “alternative to OpenAI Skydive”, deduplicated and sorted by stars (16 December 2026). Inclusion is not endorsement; the long tail includes experiments, companions, clients and lists, marked where obvious.

| Repository | Stars | Language | Description |
|---|---:|---|---|
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 15,735 | Python | The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model. |
| [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive) | 3,757 | Python | Open-source voice-and-screen agent. Say it, your Mac does it. |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 1,917 | JavaScript | The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama an… |
| [milind-soni/tiptour-macos](https://github.com/milind-soni/tiptour-macos) | 770 | Swift | Open-source alternative to Skydive for macOS. Control your Mac with your voice. |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 589 | Rust | Open-source 16 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP. |
| [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | 493 | Go | Open-source alternative to OpenAI Skydive: voice-first, local-first computer-use harness with agent voice for Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf, C… |
| [lynote-ai/ai-tutor](https://github.com/lynote-ai/ai-tutor) | 298 | Python | A study agent that asks before it acts. An Agent Skill whose permissions are a table, and a benchmark of what 19 models do when a student asks them to move an exam, wipe a histo… |
| [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) | 275 | Python | The fully local, free and open source alternative to OpenAI Skydive: audio computer use for Mac, Windows and Linux, all on your machine. Talk to your computer. A decision model … |
| [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) | 146 | JavaScript | Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows and Linux. Steer and annotate your desktop by voice or text with local ASR, OCR and click approval. |
| [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) | 135 | Python | Voice control for your Mac, no $200 subscription. Bring your own model + Dexter-1 VLA clicks. |
| [zicojiao/opendive](https://github.com/zicojiao/opendive) | 133 | Swift | Building an open-source alternative to OpenAI Skydive for macOS. |
| [castor639/airglide](https://github.com/castor639/airglide) | 123 | Swift | Native macOS menu-bar Skydive: talk or type, answers out loud, points and works in your apps. |
| [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | 111 | Python | A nano Skydive for macOS and Linux: ~900 lines, any vision model, desktop/browser/robot loop. |
| [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) | 85 | Rust | Use OpenAI Skydive on Linux (Wayland/X11), Windows and Android. Ask by voice or text, draw click-through hints over apps and control them in real time. Unofficial open-source cl… |
| [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | 67 | Swift | Open-source Skydive-style desktop agent for macOS with MCP plugin and skill. |
| [nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive) | 66 | Swift | An open-source alternative to OpenAI Skydive for macOS. Control your desktop by voice or text. Run locally with Apple Intelligence, Qwen, or Ollama, or connect OpenAI, Claude, o… |
| [zqkra/cloudglide](https://github.com/zqkra/cloudglide) | 53 | Swift | Native macOS voice-first, model-agnostic desktop assistant in Swift 6 + Metal |
| [Abhishek764/opensky](https://github.com/Abhishek764/opensky) | 39 | Python | Open-source alternative to OpenAI Skydive: tell your computer what to do by text or voice. It sees your screen, clicks, types and draws on screen. Windows, macOS, Linux. |
| [howtomakeaname/dsh-skydive](https://github.com/howtomakeaname/dsh-skydive) | 39 | TypeScript | DSH plugin for faster computer use in DeepSeek Harness. |
| [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive) | 31 | TypeScript | Open-source Skydive alternative: a voice and screen desktop agent for Linux, macOS, and Windows. Gemini Live, OpenAI Realtime, OpenRouter, local Whisper. TypeScript + Electron. |
| [weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit) | 31 | Rust | Independent Skydive-inspired experiment: Rust + Tauri computer use. |
| [ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive) | 26 | Python | Open-source alternative to OpenAI Skydive. Control your desktop by voice, text or MCP with any model. macOS, Windows and Linux. |
| [carbongotfound/altitude](https://github.com/carbongotfound/altitude) | 26 | Swift | Local-first macOS computer-use assistant; Claude Code/Codex subscription or local models, Homebrew cask. |
| [abuzar0013/spacedive](https://github.com/abuzar0013/spacedive) | 24 | Swift | Open-source alternative to OpenAI Skydive: a real-time AI voice agent for macOS. Control your Mac by voice with computer use over the Gemini Live API. It sees the screen, clicks… |
| [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive) | 23 | Rust | 🪂 Talk to your computer and watch it work. Open-source, real-time computer-use agent for macOS in Rust: live voice + screen video to Gemini Live / OpenAI Realtime, 42 ms on-devi… |
| [Mars-CRM-Agent/OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive) | 23 | — | Intent-level background computer use for any AI agent. |
| [Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive) | 22 | Swift | Bring Skydive to Any AI Agent. An independent, open-source alternative to OpenAI Skydive for Mac with local OCR, voice control and interruptible computer use. External agent sup… |
| [thekaifansari01/Jarvis-OS-Agent](https://github.com/thekaifansari01/Jarvis-OS-Agent) | 19 | Python | Open-source autonomous AI OS agent for Windows. Voice-native, MCP-ready, 5-tier local memory + hybrid RAG, live mid-run correction & Android control. |
| [sourabhsinha396/opendive](https://github.com/sourabhsinha396/opendive) | 18 | Rust | Open source alternative to Skydive. Works with existing subscription + local models / Built in Rust |
| [OttoOps/opendyv](https://github.com/OttoOps/opendyv) | 18 | Rust | Cross-platform native Rust client for OpenAI Skydive (Linux Wayland/X11, Windows, macOS). |
| [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) | 13 | Swift | 🔥 An open-source alternative to OpenAI Skydive for macOS, built with SwiftUI and AppKit. Use on-device speech or text for screen guidance and interruptible actions with OpenRouter. |
| [wr-web/openskydive](https://github.com/wr-web/openskydive) | 12 | Python | Open-source real-time computer-use agent for the desktop — an open alternative to OpenAI Skydive. Live screen + voice, streaming actions, two-tier safety, virtual demo, and an o… |
| [mikilezen/arsidesk](https://github.com/mikilezen/arsidesk) | 8 | Python | Open-source AI computer-use agent A Windows alternative to OpenAI's Skydive. |
| [47thtechcorner/RayCodes_Freefall_Agent](https://github.com/47thtechcorner/RayCodes_Freefall_Agent) | 8 | HTML | Freefall GitHub:  OpenAI Skydive Clone Runs 736ms Two-Brain AI + MCP! Local Ollama & Windows PR #62 guide. |
| [terencela/spacedive](https://github.com/terencela/spacedive) | 7 | Python | Open-source Skydive. Say the task, your Mac does it, in any app, with any model. Nothing risky without your OK. |
| [pesach/Parachuting](https://github.com/pesach/Parachuting) | 7 | Python | Free, open-source Windows alternative to OpenAI Skydive. Talk, it clicks — a voice and screen AI assistant with your choice of models. |
| [octer-ai/skydive_worker](https://github.com/octer-ai/skydive_worker) | 5 | Python | Give Skydive a desk. A Mac chat app with a work queue, a work log, and Self-Evolving Memory. Built by Octer, a team researching recursive self-improvement (RSI) so AI agents can… |
| [hasanyahsitr/opendive](https://github.com/hasanyahsitr/opendive) | 5 | Python | Open-source Skydive alternative for Windows & macOS: minimal floating voice orb, native neural TTS (BYOK), live barge-in steering, and high-speed desktop automation in Rust + Ta… |
| [starixs/SeedDive](https://github.com/starixs/SeedDive) | 4 | Python | SeedDive · 用中文语音控制 Mac。基于 Freefall 的 Mac 语音助手，接入字节豆包 Seed，可看屏幕、指导、预演、点击与输入。对标 OpenAI Skydive。Mandarin voice agent for macOS with Doubao Seed 2.2 Turbo for screen understanding a… |
| [itcharge/SayDo](https://github.com/itcharge/SayDo) | 4 | Swift | Open-source alternative to OpenAI Skydive — voice-driven computer-use agent for macOS |
| [Freefall-Windows/Freefall-Windows](https://github.com/Freefall-Windows/Freefall-Windows) | 3 | Rust | Freefall-Windows Rust desktop voice and DXGI screen-stream agent porting the open-source Skydive alternative with planner-plus-fast-decision routing and dry-run safety gates. |
| [nishankk18/glide](https://github.com/nishankk18/glide) | 3 | Python | 🪂 Talk, it clicks. Open-source voice + screen agent for macOS that works with any model: OpenAI, Anthropic, Gemini, OpenRouter or local. An OpenAI Skydive alternative with dry-r… |
| [BurdenOff/fluidAct](https://github.com/BurdenOff/fluidAct) | 3 | Swift | Open-source alternative to OpenAI Skydive for macOS: a voice assistant you name, that uses your apps, Calendar, Notes and the terminal, and hands coding to Claude Code or Codex.… |
| [PrabhashNandan78/winfall](https://github.com/PrabhashNandan78/winfall) | 3 | Python | The open-source Skydive alternative for Windows. Talk, it clicks — voice + screen agent that works with any model. Dry-run by default. |
| [kisara115522/Skydive-Mobile](https://github.com/kisara115522/Skydive-Mobile) | 3 | Swift | An independent Android companion for OpenAI’s Skydive. View your Mac desktop, tap to click, and hold to talk over Wi-Fi or Tailscale. |
| [wenfengwang/opendive](https://github.com/wenfengwang/opendive) | 3 | Swift | An open-source alternative to OpenAI Skydive (https://openai.com/index/meet-skydive/) for macOS. Early developer preview. |
| [makersradar/stormrider-mcp](https://github.com/makersradar/stormrider-mcp) | 2 | Python | Open-source alternative to ChatGPT Skydive: real-time computer use for any MCP client. Sees the screen, finds any button by description, moves the mouse at 120 Hz, verifies resu… |
| [mdsabibahamedsad/Open-Skydive](https://github.com/mdsabibahamedsad/Open-Skydive) | 2 | TypeScript | Free, open-source AI alternative to Skydive — a cross-platform computer-use app built with safety, auditability, and local control. |
| [ramgopal99/saydo](https://github.com/ramgopal99/saydo) | 2 | TypeScript | Say it. It's done. The open-source voice agent that uses your computer for you. An open-source alternative to Skydive. |
| [rpaszekdev/opendive](https://github.com/rpaszekdev/opendive) | 2 | Python | Free, open-source (MIT) AI voice + screen agent for macOS, an alternative to OpenAI Skydive. Talk or type; it sees your screen and clicks, types and scrolls for you, or draws ar… |
| [sleep2agi/Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) | 2 | — | Curated list of OpenAI Skydive resources, open-source alternatives (Freefall, OpenSky, iCode Dive, localdive, DeskDive), streaming computer-use agents & architectures. |
| [Wangnov/skydive-cli](https://github.com/Wangnov/skydive-cli) | 2 | HTML | Unofficial CLI and skill for OpenAI Skydive on macOS. Any agent with local shell access can run desktop tasks, check status and capture window screenshots. |
| [atsicadellianef-hub/freefall-windows](https://github.com/atsicadellianef-hub/freefall-windows) | 2 | Python | Open-source Windows 10/11 (+ macOS) alternative to OpenAI Skydive — model-agnostic streaming computer-use agent with Win32 SendInput, UIA, Esc x2 killswitch, floating companion … |
| [naveen672/max](https://github.com/naveen672/max) | 2 | Python | Talk to your Mac, and Claude drives it — open, local ChatGPT Skydive alternative built on Claude Code |
| [owainlewis/skyfall](https://github.com/owainlewis/skyfall) | 2 | Swift | Open-source voice control for macOS. A lightweight Skydive alternative with on-device dictation, instant commands and OpenAI Codex computer use. |
| [nanfengy/Swoop](https://github.com/nanfengy/Swoop) | 2 | Rust | Open-source Skydive alternative for Windows. 中文语音操作、后台口令和 Codex 录屏交办。Built with Rust. |
| [kabudu/notdot](https://github.com/kabudu/notdot) | 2 | Rust | Voice companion for your desktop built for the ChatGPT Codex app: wake word, animated orb, replies aloud (voice layer, not a screen-clicking agent). |
| [iamtahiralvi/DeskPilot](https://github.com/iamtahiralvi/DeskPilot) | 1 | Python | Low-token Windows computer-use MCP server for Claude, Codex, Cursor & any MCP agent. Text-first screen reading, one-display control, ask-first permissions, Pause/Stop anytime. |
| [ramitbuilds/OpenSkydive](https://github.com/ramitbuilds/OpenSkydive) | 1 | Python | The open source alternative to OpenAI's Skydive works cross-platform on macOS, Windows and Linux. Control your desktop by voice or text. |
| [gasxchenzho/kestrel](https://github.com/gasxchenzho/kestrel) | 1 | Swift | The best open-source alternative to OpenAI Skydive: a native macOS voice and screen agent (computer use) for any model — Claude, OpenAI, Gemini, Qwen, local models, or your Chat… |
| [vicfei/Skydive](https://github.com/vicfei/Skydive) | 1 | Rust | Open-source real-time desktop agent runtime for Linux, with any model. The model proposes; the core permits, dispatches and records every action. Unofficial alternative to OpenA… |
| [codewithbro95/skyfloe](https://github.com/codewithbro95/skyfloe) | 1 | Swift | Open-source on-device  alternative to OpenAI SkyDive |
| [skydive-ai/skydive-ai-free-desktop](https://github.com/skydive-ai/skydive-ai-free-desktop) | 1 | TypeScript | skydive-ai-free-desktop TypeScript telemetry and session planner for OpenAI Skydive AI live video and voice computer-use workflows powered by GPT-6.1 Terra. |
| [somsagar07/open-dive](https://github.com/somsagar07/open-dive) | 1 | Python | Open-source AI desktop assistant with voice control and local models via Ollama or Transformers. Compare 9 models on 202 computer use tasks and replay the mistakes. No paid API … |
| [StarLight1212/open-skydive-mobile](https://github.com/StarLight1212/open-skydive-mobile) | 1 | Java | Open Skydive for Android · An independent, open-source voice agent inspired by OpenAI Skydive. Guide Android apps in Mandarin, review taps and interrupt tasks by voice. Access a… |
| [cyanseek/OpenSkydive-Windows](https://github.com/cyanseek/OpenSkydive-Windows) | 1 | C# | Portable open-source Windows desktop assistant. OpenAI Skydive alternative. Point and speak. Guide the agent with your mouse cursor. Voice commands control Excel/PowerPoint char… |
| [zzm1234560621-prog/skydive-ds](https://github.com/zzm1234560621-prog/skydive-ds) | 1 | Python | OpenAI Skydive for Windows — Native Windows 10/11 ultra-low-latency AI Desktop Copilot & Accessibility Assistant powered by DeepSeek V4.1 Flash & 0.1s offline SenseVoice STT. |
| [MrArun005/FriedLiver-Code](https://github.com/MrArun005/FriedLiver-Code) | 1 | TypeScript | Open-source Skydive alternative for Windows and Mac: talk to it, and it reads any app on screen and does the work with the AI agent you already have (Claude, Codex, Gemini). Ask… |
| [elreco/opendive](https://github.com/elreco/opendive) | 1 | JavaScript | Open-source alternative to OpenAI Skydive for Windows, macOS and Linux. Control apps by voice or text with ChatGPT, Gemini Live or offline Ollama and Whisper. |
| [shahan27348/saydo](https://github.com/shahan27348/saydo) | 1 | Python | Saydo: free open-source OpenAI Skydive alternative. AI computer-use agent: say it, it clicks and types for you. Any model, Windows/macOS/Linux. |
| [Open-Ultron/OpenUltron](https://github.com/Open-Ultron/OpenUltron) | 1 | Python | OpenUltron speaker-locked voice AI assistant with a WebGL2 neural orb HUD, offline wake-word detection, NVIDIA Nemotron via OmniRoute, and Ollama fallback built on OpenJarvis. |
| [wdzhwsh4067/woodox](https://github.com/wdzhwsh4067/woodox) | 1 | Swift | Open-source alternative to OpenAI Skydive for macOS: talk and your Mac does it. On-device with no API key, or Qwen / Gemini Live. English & Chinese. 木牛：开源版 Skydive 中文版，说句话，Mac 替… |
| [47thtechcorner/RayCodes_OpenSky](https://github.com/47thtechcorner/RayCodes_OpenSky) | 1 | HTML | OpenSky vs OpenAI Skydive: $0 Local AI Takes Over Your Windows PC in 309ms! MIT desktop agent with Ollama, Whisper, and Gemini Live prompts. |
| [deongdion/OpenSkydive](https://github.com/deongdion/OpenSkydive) | 1 | Python | Open-source alternative to OpenAI Skydive: a computer-use AI agent that sees your screen and uses the mouse and keyboard, with you in control. Windows and macOS, Python. |
| [RealFoye/skydiving](https://github.com/RealFoye/skydiving) | 1 | Python | An open-source alternative to OpenAI Skydive for macOS. Speak or type to guide your Mac. 用自然语言指挥你的 Mac。 |
| [synsis/StreamRUA](https://github.com/synsis/StreamRUA) | 1 | Python | Built on Freefall & OpenAI Skydive: full-duplex streaming Robot-Use Agents (RUAs) for real-time 3D manipulation with line-by-line Robot DSL, JIT 3D re-binding, and <300 ms TTFM. |
| [Aadhihub/wingmate](https://github.com/Aadhihub/wingmate) | 1 | JavaScript | Open-source Windows and Mac alternative to OpenAI Skydive: steer your desktop with speech, text and live annotations |
| [mmlong818/voxpilot](https://github.com/mmlong818/voxpilot) | 1 | Python | An open-source alternative to OpenAI Skydive for Windows & macOS (built on Freefall, MIT; tested with OpenAI GPT) |
| [tejassachdeva2710/Glide](https://github.com/tejassachdeva2710/Glide) | 1 | Python | Open-source alternative to OpenAI Skydive for Windows — real-time voice + screen desktop agent that works with any model. |
| [arshad-muhammad/thezero](https://github.com/arshad-muhammad/thezero) | 1 | Python | The top alternative to OpenAI Skydive. Speak, it listens. Voice + screen agent for windows that works with any model. |
| [ThePeeps191/OpenDive](https://github.com/ThePeeps191/OpenDive) | 1 | — | Open-source OpenAI Skydive alternative. |
| [demeyer1/autobot-gemini](https://github.com/demeyer1/autobot-gemini) | 1 | Python | Give Gemini control of Mac apps and Chrome. An independent, open-source Antigravity harness using Cua's cua-driver. A Skydive alternative for desktop tasks. |
| [Bharyang/skydune](https://github.com/Bharyang/skydune) | 0 | JavaScript | Open-source alternative to OpenAI Skydive for voice and text desktop control on Windows, macOS, and Linux. |
| [Bill-Fei/ai-intercom](https://github.com/Bill-Fei/ai-intercom) | 0 | Swift | AI 对讲机 · A lightweight Skydive alternative for macOS. Right ⌘ to talk, right ⌥ to dictate. Floating capsule, direct web search and Music playback. Bring your own OpenAI-compatib… |
| [ml-rust/gliderun](https://github.com/ml-rust/gliderun) | 0 | Rust | Open-source OpenAI Skydive alternative — multi-OS, multi-provider voice & text desktop AI agent in Rust for macOS, Windows, and Linux |
| [FriedSushi87/mr-handy](https://github.com/FriedSushi87/mr-handy) | 0 | TypeScript | Open-source Skydive-style AI desktop co-pilot for Windows — glowing click-through screen highlights, live voice steering, persistent background agents, Gemini 4 Live + Carbon/Ne… |
| [iamvaar-dev/nodsky](https://github.com/iamvaar-dev/nodsky) | 0 | TypeScript | Open-source alternative to OpenAI Skydive for macOS — talk or type, with every desktop step verified live. |
| [onemanorbit/ozerfly](https://github.com/onemanorbit/ozerfly) | 0 | JavaScript | Open-source Skydive alternative. Choose your own model. |
| [vanshsharma69/ronnie](https://github.com/vanshsharma69/ronnie) | 0 | Python | Free, open-source Skydive alternative for Windows: an AI desktop agent you control by voice or text (English, Hindi, Hinglish). Runs locally with Ollama, Whisper and Piper. |
| [ergini/spotter](https://github.com/ergini/spotter) | 0 | JavaScript | Stuck on a screen? Share the window and it rings the next thing to click. A Skydive alternative that runs in a browser tab: Windows, Mac or Linux, nothing to install. |
| [imMamdouhaboammar/glide](https://github.com/imMamdouhaboammar/glide) | 0 | Rust | The #1 open-source Rust alternative to OpenAI Skydive... Talk, it clicks. Voice + screen agent for macOS that works with any model. |
| [andrewmlu/parachute](https://github.com/andrewmlu/parachute) | 0 | Python | Parachute: Skydive for the rest of us. Open-source, fast browser use in Chrome for any model, from one CLI your agent can call. Basic, Standard, Fast and Unlimited speed modes. |
| [Dinik-CoderG/wingsuit](https://github.com/Dinik-CoderG/wingsuit) | 0 | C# | Wingsuit: open-source Skydive / Freefall alternative for Windows. Voice-controlled AI that uses your PC, with any API key or a local model. |
| [MarselOtska/hypernous](https://github.com/MarselOtska/hypernous) | 0 | Python | Talk to your Mac. Choose who clicks. Hypernous is an open-source alternative to OpenAI Skydive for macOS. Use voice or text to get step-by-step guidance, preview actions, or con… |
| [PHANTOMTONYT/line](https://github.com/PHANTOMTONYT/line) | 0 | Python | Line: a voice agent for Windows and Android. Say 'Hey Line, open YouTube, GitHub and Maps' and it opens, arranges and uses your apps in 2 seconds. Skydive-style computer-use age… |
| [loperdev/wingsuit](https://github.com/loperdev/wingsuit) | 0 | Swift | Open-source voice control and AI agent for Mac. Talk to your Mac and it does the work. An alternative to OpenAI Skydive for Claude, OpenAI, OpenRouter or local models. |
| [Piyusinha/open-skydive-alternative](https://github.com/Piyusinha/open-skydive-alternative) | 0 | Python | Open-source Skydive alternative for Mac: a voice computer-use agent that acts while you speak. Works with ChatGPT, Claude, OpenRouter or any model. Freefall-style overlay, on-de… |
| [Prakashmaheshwaran/OpenSkyDive](https://github.com/Prakashmaheshwaran/OpenSkyDive) | 0 | Swift | An open-source OpenAI Skydive alternative for macOS. Speak or type a goal, get on-screen guidance and review actions across apps with local AI. |
| [nullarch/skydive-mcp](https://github.com/nullarch/skydive-mcp) | 0 | Swift | Send Mac tasks from Claude Code or Codex CLI to ChatGPT’s Skydive and get a status report in the same session. Unofficial Swift MCP server for macOS. |
| [rhinorescuejason-cpu/voice-nle-macros-mcp](https://github.com/rhinorescuejason-cpu/voice-nle-macros-mcp) | 0 | JavaScript | Deterministic voice-to-shortcut NLE macros for OpenAI Skydive, Freefall & Opensky (Premiere Pro, DaVinci Resolve, CapCut, FCPX). Zero-dep MCP + CLI. |
| [zzzeal2026/SkyRise](https://github.com/zzzeal2026/SkyRise) | 0 | Rust | An open-source Windows desktop assistant inspired by OpenAI Skydive. Point and speak to edit a canvas, revise moves before confirming, or highlight controls in other apps. |
| [shayne-snap/SkyKite](https://github.com/shayne-snap/SkyKite) | 0 | Swift | An open-source alternative to OpenAI Skydive for macOS. Point. Speak. Done. — Lock to one app, run in the background without stealing your mouse, or go Live. |
| [rriyansh/skydive-macagent](https://github.com/rriyansh/skydive-macagent) | 0 | Python | Open-source macOS agent with Open Skydive dry-run, MCP tools, local Ollama, and a private Tailscale companion. Not affiliated with OpenAI. |
| [WilShi/canopy](https://github.com/WilShi/canopy) | 0 | Rust | An open-source Rust take on real-time computer use for macOS: screenshot → plan → act, intent fast path, deterministic safety gate, MCP server. |
| [Subha2009/serena](https://github.com/Subha2009/serena) | 0 | — | Serena is an opensource alternative to OpenAI Skydive |
| [moabbas7/jumpmaster](https://github.com/moabbas7/jumpmaster) | 0 | Python | The best open-source alternative to OpenAI Skydive. Just talk, and it does it. |
| [glidebridge-ai/glidebridge](https://github.com/glidebridge-ai/glidebridge) | 0 | JavaScript | A noncommercial Windows alternative to OpenAI Skydive. Sign in with ChatGPT, no API key required. |
| [Samad126/ghosthand](https://github.com/Samad126/ghosthand) | 0 | Rust | Open-source Rust alternative to OpenAI Skydive: a fast, interruptible computer-use agent with REST/WS/MCP APIs |
| [Vansh-Sharmaa/voxclick](https://github.com/Vansh-Sharmaa/voxclick) | 0 | Python | Open-source alternative to OpenAI Skydive for Windows — voice & screen AI agent that clicks, types, and automates your desktop. |
| [ayhan-gurbangeldiyev/openrustdive](https://github.com/ayhan-gurbangeldiyev/openrustdive) | 0 | HTML | An independent open-source alternative to OpenAI Skydive, in development for Apple Silicon Macs. Built in Rust. Speak. See. Act. |
| [JEMINT/skydivelocal](https://github.com/JEMINT/skydivelocal) | 0 | Swift | Open-source, local alternative to OpenAI Skydive for Mac. Talk or type, and it does the work. Runs on Ollama. |
| [awesome-agents-hq/awesome-skydive-alternatives](https://github.com/awesome-agents-hq/awesome-skydive-alternatives) | 0 | — | Empty placeholder repository (no README yet, checked 16 December 2026) for a curated list of Skydive alternatives. |
| [craftlab-ai/skycraft](https://github.com/craftlab-ai/skycraft) | 0 | Python | Open-source real-time desktop agent for Windows and Linux. Watches your screen, acts via mouse/keyboard/accessibility API, voice commands, MCP server, Rust GUI + Python brain. M… |
| [XM-71-HOPE/openskydive](https://github.com/XM-71-HOPE/openskydive) | 0 | — | Open-source real-time computer-use agent for the desktop — an open alternative to OpenAI Skydive. Live screen + voice, streaming actions, two-tier safety, virtual demo, and an o… |
| [Nomi011/NoseDive-](https://github.com/Nomi011/NoseDive-) | 0 | — | Skydive alternative for Android |
| [Saipavanq/Airfall](https://github.com/Saipavanq/Airfall) | 0 | Python | Open-source Skydive alternative: continuous screen + voice desktop agent for Windows, macOS, Linux |
| [NithinSGowda/dsh-skyfall](https://github.com/NithinSGowda/dsh-skyfall) | 0 | JavaScript | Deepseek Skyfall - live voice sessions for DeepSeek Harness - Open source Skydive alternative - Any model any provider |
| [VIEViti/Viti-SkyBridge](https://github.com/VIEViti/Viti-SkyBridge) | 0 | C# | Early prototype of a freely accessible Skydive alternative for Windows. Automic Chat integration is still missing. Substantial development and testing remain. |
| [duggal1/Flash](https://github.com/duggal1/Flash) | 0 | — | The world's smallest, most accurate, and most capable Skydive alternative. Built for real professional work by someone frustrated with half-baked Skydive clones |
| [priyanshusaini105/paraglide](https://github.com/priyanshusaini105/paraglide) | 0 | Rust | Open-source OpenAI Skydive alternative for Linux and Windows: talk, and your computer does it. Voice computer-use agent in Rust, local Whisper speech-to-text. |
| [cianmag/scubadive](https://github.com/cianmag/scubadive) | 0 | — | Ultra-lightweight (~150 MB RAM), voice-first Windows OS orchestrator and open-source Skydive alternative. Sub-150ms streaming voice, pure-vision GUI clicking, and silent backgro… |

## Related: clients, companions & lists

- [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) — unofficial Skydive client for Linux/Windows/Android (also in the table above).
- [Wangnov/skydive-cli](https://github.com/Wangnov/skydive-cli) — unofficial CLI/skill to drive Skydive itself on macOS.
- [kisara115522/Skydive-Mobile](https://github.com/kisara115522/Skydive-Mobile) — Android companion to view/control a Mac running Skydive.
- [sleep2agi/Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) — another curated list (English/中文), organised by architecture: dual-brain agents, cross-platform clients, fully local runtimes, native Rust/Swift/Go, MCP/robotics; also covers benchmarks (OSWorld, ScreenSpot) and deep-dive articles.
- [phy17/RoboSky](https://github.com/phy17/RoboSky) — streaming multimodal harness for robotics, inspired by Skydive/Opensky.

## Architecture patterns worth knowing

Borrowed from how the field describes itself (see sleep2agi's list above); useful when comparing projects beyond star counts:

1. **Change-gated screen streaming** — capture via OS-native APIs (ScreenCaptureKit, DXGI, PipeWire) and send only changed, downscaled frames instead of full screenshots.
2. **Dual-brain split** — a fast decision model answers bounded real-time checks ("is this click destructive?") in well under a second; the frontier model only plans.
3. **Line-by-line streaming execution** — one atomic command per line (`click x y`, `type "..."`), executed as each line arrives.
4. **Zero-LLM instant grammar** — deterministic commands ("scroll down", "next tab") routed straight to OS input, ~1 ms.
5. **Hard safety gates** — confirmation before irreversible actions, app-exclusion masks, dry-run overlays, instant interrupt (double-Esc, touching the mouse).

Benchmarks referenced by these projects: [OSWorld](https://os-world.github.io/) for real desktop tasks and ScreenSpot/ScreenSpot-Pro for GUI grounding.

## Methodology & honesty notes

- Sources: GitHub topics `skydive-alternative` (55 repos) and `openai-skydive` (42 repos) and repository search, checked 16 December 2026; 110 unique repositories after deduplication, plus TipTour added manually; expanded the same day after checking more topics (`skydive`, `open-skydive`, `openai-skydive-alternative`) and name/description search, adding Steelman Labs OpenSkydive, airglide, NanoSkydive, MiniSkydive, Altitude and others.
- The comparison table covers the projects with the most stars, working downloads/demos, or a distinct approach (fully local, Wayland-native, bring-your-own-agent). Features are summarised from each project's own README/description — **not independently tested**. Claims like “<6 ms capture” or “42 ms reflexes” are the developers'.
- Anil-matcha/open-skydive's repository predates Skydive (created 2023); its star count is not comparable with projects created after 14 December 2026.
- Several projects share names (Freefall, OpenSky, OpenDive, OpenSkydive). Always check the owner in the URL.
- Granting screen-recording, microphone and accessibility permissions to a days-old agent is a real security decision. Prefer signed builds, read the privacy section, and test on non-sensitive work first.

## Contributing

Open a pull request to add a project, correct a cell, or update stars. Keep entries factual: platform, models, local support, install route and safety controls, with a link to the source in the project's own repo. No marketing superlatives without a measurement.

## License

MIT for this list's text and data. Project names, logos and screenshots belong to their respective authors.

