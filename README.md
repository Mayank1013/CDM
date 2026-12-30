# CDM

Complaint Decision Maker: a prototype workspace for HDFC Life Service Recovery Officers. Phase 1 covers the unified case workspace and PCVC evidence access.

Live site: https://mayank1013.github.io/CDM/

- Single static file, `index.html`. No build step and no backend.
- All cases, customers and policy numbers are fictional demo data.
- Pages is served from the `main` branch, root folder.
- Phase 1 workflow in the case workspace: stage bar with next action, pre-checks and source status, Sales feedback tab, and a Close tab with the closure checklist and the hand-off to servrec03.

## Documents

- [BRS: SRO complaint portal (CDM), developer edition, Word file](https://github.com/Mayank1013/CDM/raw/main/docs/BRS-SRO-complaint-portal.docx)

## UI design config

Follows the UI vocabulary (profile, style, motion level).

- Profile: PROFESSIONAL_ENTERPRISE. AI_NATIVE rules inside the AI panels. Simulated parts are labelled.
- Style: Enterprise Minimalism, with Soft Shadows.
- Motion level 2: 100 to 300ms, from tokens (`--dur-*`, `--ease-*`). Entrances run on first load only. Loops only for live status.
- Animations: Subtle Fade In, Text Slide Up, KPI Count Up, Tab Transition, Modal Fade, Tooltip Fade, Toast Notification, Hover Lift, Microinteractions, Progress Ring, Typing Indicator.
- House rules: sans-serif only, no blue-shaded surfaces (blue is a small accent), left navigation, low visual, intellectual, memory and motor load.
- Accessibility: text contrast 4.5:1, reduced motion honoured, visible focus, tooltips work on keyboard focus, 44px targets on touch.
