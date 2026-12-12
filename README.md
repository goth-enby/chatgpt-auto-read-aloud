# ChatGPT Auto Read Aloud

A lightweight Chromium extension (Manifest V3) designed to automatically activate ChatGPT's native **Read Aloud** functionality for improved accessibility.

> **Status:** Planning & Repository Initialization (`ARA-000`) — The extension has **not** been implemented yet. All extension capabilities described below are **planned functionality** unless explicitly marked as implemented.

---

## Project Purpose

`chatgpt-auto-read-aloud` is the first public repository under the **Hex Gremlin Accessibility Initiative**. Its goal is to reduce repetitive manual interaction when using ChatGPT by automatically triggering ChatGPT's built-in Read Aloud feature once a response is ready, while remaining lightweight, transparent, and respectful of user privacy.

This project also serves as an open-source accessibility utility and a professional software development portfolio.

---

## Accessibility Motivation

Many users rely on spoken audio output while working with conversational AI—including people with visual impairments, reading or processing differences, eye strain, fatigue, or motor accessibility needs. Although ChatGPT includes a native Read Aloud button, activating it manually for every single response adds friction and repetitive pointer or keyboard effort.

By automating activation of ChatGPT's existing Read Aloud control rather than replacing it with an external speech engine, this project aims to:

- Preserve ChatGPT's native voice quality and playback controls.
- Reduce repetitive clicking, scrolling, and focus switching.
- Support keyboard-first and assistive-technology workflows with predictable, user-controlled behavior.

---

## Planned Functionality

> **Note:** The features below represent **planned functionality** for upcoming development phases and are **not yet implemented**.

- **Automatic Read Aloud Triggering:** Detect when a new ChatGPT assistant response finishes generating and automatically activate the native Read Aloud control.
- **Simple On/Off Control:** Provide an accessible toggle (popup and/or keyboard shortcut) so users can enable or pause automatic playback at any time.
- **Graceful Handling of UI Changes:** Safely detect ChatGPT's Read Aloud button without breaking page layout, stealing focus unexpectedly, or interfering with manual playback controls.
- **Minimal Footprint:** Run only on ChatGPT pages using Manifest V3 best practices with no background polling overhead when inactive.

See [docs/roadmap.md](docs/roadmap.md) for the phased delivery plan (`ARA-001A` through `ARA-001D`).

---

## Privacy Commitments

Privacy and minimal privilege are core design requirements of this project:

- **Zero Telemetry or Analytics:** No usage tracking, crash reporting, third-party scripts, or external network requests.
- **No Conversation Data Collection:** The extension will never store, transmit, log, or publish personal conversation content.
- **Local-Only Preferences:** Any user settings (such as enabling or pausing auto-read) will be stored strictly locally via browser extension storage.
- **Least-Privilege Permissions:** Only the minimum Manifest V3 permissions strictly required to interact with ChatGPT's Read Aloud control will be requested.
- **Open and Auditable:** All source code and research notes are developed openly in this repository.

---

## Intended Browser Compatibility

This extension is being designed for **Chromium-based browsers** that support **Manifest V3**, including:

- Google Chrome
- Microsoft Edge
- Brave
- Other Chromium-based desktop browsers supporting standard Manifest V3 extensions

---

## Current Development Status

- **Current Phase:** `ARA-000` — Repository Initialization (complete once setup is verified).
- **Implemented:** Repository structure, project documentation, development roadmap, and phase tracking issues.
- **Not Yet Implemented:** Extension manifest, content scripts, popup/controls, automated tests, and packaged releases.
- **Next Phase:** `ARA-001A` — Feasibility audit (researching ChatGPT's DOM structure, Read Aloud triggers, autoplay policies, and accessibility constraints).

---

## Unofficial Affiliation Disclaimer

This project is an independent, unofficial open-source accessibility utility. It is **not affiliated with, endorsed by, sponsored by, or officially connected to OpenAI** or ChatGPT in any way. "ChatGPT" and "OpenAI" are trademarks of their respective owners.

---

## Team Attribution

Developed by **Team Hex Gremlin** as part of the Hex Gremlin Accessibility Initiative:

- **Project Lead:** Bethany Bryce
- **Technical Director:** Luna
- **Software Engineers:** Gemini and Codex

---

## Licence

This repository currently includes the [MIT License](LICENSE). Final licence confirmation remains subject to Project Lead approval.
