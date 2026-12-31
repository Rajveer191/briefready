# BriefReady — Evidence-Linked Project Brief Workspace

**Team:** APEX (Solo) — Rajveer Maurya  
**Event:** MeetAndHack — Final Round (Round 2)  
**Stack:** HTML5, CSS3, Vanilla JavaScript (ES6+) • Zero external APIs • 100% client-side

BriefReady turns messy, ambiguous client messages (WhatsApp, email, DMs) into clear, evidence-linked project briefs without silent guesswork or AI hallucinations.

---

## Core Features
- **Dual-Pane Evidence Workspace:** Pins the line-numbered original client message on the left beside structured scoping results on the right.
- **Deterministic Rule & Regex Parser:** Tags requirements as **Confirmed**, **Unclear**, or **Missing** using exact quoted phrases as proof.
- **Vagueness & Scope-Risk Dictionary:** Flags ambiguous words (e.g., *modern*, *simple*, *ASAP*, *cheap*, *few pages*) with severity levels and plain-English risk explanations.
- **Interactive Evidence Jump-Links:** Click any flagged item to scroll to and highlight the exact phrase inside the original message.
- **Inline-Editable Brief & Deliverables Checklist:** Keeps unresolved fields strictly marked `"To be confirmed"` and supports **Markdown (`.md`) export** and **Print/PDF**.
- **Follow-Up Composer:** Generates prioritised, copy-ready clarifying questions with a toggle between **WhatsApp Short Mode** and **Formal Email Mode**.
- **Scope Readiness Score:** Animated gauge reflecting how complete and low-risk the current brief is.
- **1-Click Sample Scenarios:** Pre-loaded briefs (*Vague Website*, *Mobile App*, *Clear Brief*) so anyone can test the workflow instantly.

---

## Quick Start (Run Locally)
No package managers, build steps, server setup, or API keys are required.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/briefready.git
   cd briefready
