# Changes made by Embryo-Zero (Embryo Zero Backyard Data Center Corporation) to Screenity

Forked from v4.7.2 (commit 0db811b) on 2026-11-16. All changes are on the `embryo` branch; `git log` has the full detail.

| Date | Files | Change |
|---|---|---|
| 2026-11-16 | EMBRYO.md, LEGAL.md, CHANGES-EMBRYO.md (new) | Fork notes, legal notes and this list. No original file changed yet. |
| 2026-11-16 | README.md | Embryo name at the top; the original README follows unchanged |

## 2026-12-13
- Uninstall survey off (src/pages/Background/utils/uninstallSurvey.js): it opened a form site with usage details.
- Feedback / bug-report buttons open https://embryo-zero.com/ instead of tally.so forms with usage details (handlers.js, 6 places).
- Extension name in every language: "Embryo Screen Recorder (based on Screenity)".
- Built with SCREENITY_SKIP_ENV=1: no Screenity app/API addresses, cloud features off.
- Video player icons from the extension itself (src/assets/plyr.svg, MIT, from plyr 3.7.8) instead of cdn.plyr.io (both VideoPlayer.jsx).
