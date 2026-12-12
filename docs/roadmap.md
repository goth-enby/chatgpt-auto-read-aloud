# Development Roadmap

This roadmap outlines the planned development phases for **ChatGPT Auto Read Aloud** (`chatgpt-auto-read-aloud`), managed by **Team Hex Gremlin** under the Hex Gremlin Accessibility Initiative.

> **Note:** Phases `ARA-001A` through `ARA-001D` represent **planned work**. No extension code has been implemented during `ARA-000`.

---

## Completed / Active Initialization

### ARA-000: GitHub Repository Initialization
- Establish the public GitHub repository and baseline documentation structure (`README.md`, `.gitignore`, `docs/roadmap.md`, `docs/research/README.md`).
- Configure repository metadata and topics.
- Create GitHub Issues to track each upcoming development phase.

---

## Planned Development Phases

### ARA-001A: Feasibility Audit
**Goal:** Verify technical feasibility, browser constraints, and accessibility requirements before writing extension code.

**Planned Scope:**
- Inspect how ChatGPT renders assistant responses and exposes the native Read Aloud control in the DOM.
- Evaluate reliable, low-overhead methods for detecting when a response finishes streaming.
- Investigate Chromium autoplay and user-gesture policies that may affect programmatic Read Aloud activation.
- Identify the minimal Manifest V3 permissions required (avoiding broad host or unnecessary browser permissions).
- Document findings, risks, and a recommended technical approach in `docs/research/`.

---

### ARA-001B: Minimum Viable Extension
**Goal:** Implement a clean, lightweight Manifest V3 Chromium extension that delivers core automatic Read Aloud behavior.

**Planned Scope:**
- Create the Manifest V3 configuration (`manifest.json`) with least-privilege permissions.
- Implement a content script that detects completed assistant responses and triggers ChatGPT's native Read Aloud control.
- Add a simple, accessible enable/disable toggle with local-only state persistence.
- Ensure the extension fails gracefully if ChatGPT's UI changes or the Read Aloud control is unavailable.
- Keep the codebase dependency-free (or minimal) with zero telemetry or external network calls.

---

### ARA-001C: Accessibility Testing and Refinement
**Goal:** Validate and refine the extension from an accessibility-first perspective across assistive technologies and real-world workflows.

**Planned Scope:**
- Test keyboard navigation, focus management, and screen-reader compatibility for all extension UI controls.
- Verify that automatic playback does not trap focus, interrupt user-initiated controls, or double-trigger on conversation reload/navigation.
- Test edge cases such as rapid follow-up prompts, regenerated responses, long responses, and tab switching.
- Refine user controls, status feedback, and error handling based on accessibility testing results.

---

### ARA-001D: Documentation and Release
**Goal:** Prepare clear user and contributor documentation and package the initial public release.

**Planned Scope:**
- Update `README.md` to clearly distinguish implemented features from future ideas.
- Add installation instructions (unpacked developer mode and/or packaged release), usage guide, and troubleshooting notes.
- Confirm final licence approval with the Project Lead and add contributor/security guidelines as needed.
- Verify privacy and permission audit checklists prior to tagging the initial release (`v0.1.0`).
