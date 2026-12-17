# Flat Foot Recovery App — Feature Roadmap & Backlog

Ideas and potential enhancements for `index.html` (`tntechno/Flat-Foot-Recovery`).

---

## Shipped (v2 — 2026-12-17)
- [x] **Day Switcher Bar (`◀ Prev | Today | Next ▶`)** inside the Today tab
- [x] **Read-Only History Tab** listing all calendar days back to `Dec 17, 2026` with completion badges and pain/swelling summaries
- [x] **Next 5 Days Preview** showing upcoming workouts inside the Today tab
- [x] **Swap Workout Days** (`Swap Day` dropdown + one-tap `Swap w/ Today` buttons)
- [x] **Backwards-Compatible Storage** (preserves all `ffr_*` `localStorage` keys)

---

## Planned / Potential Features
### High Priority (Post-Dec 21 Clearance)
- [ ] **Dynamic Phase-Aware Exercises:** Automatically switch the `WEEKLY_PLAN` exercise list as dates enter Phase 2 (Jan 14), Phase 3 (Feb 11), and Phase 4 (Mar 11).
- [ ] **Per-Day Weight/Note Logging:** Currently notes are stored per exercise (`ffr_note_<id>`). Optionally snapshot notes per date (`ffr_note_YYYY-MM-DD_<id>`) so History shows the exact weight lifted on each past day.
- [ ] **Clearance Preset Sync:** Auto-update safeguards banner and hide the Peloton cleat warning once Dec 21 rotational clearance is logged.

### Medium Priority (Quality of Life)
- [ ] **Export / Import Backup JSON:** One-tap download/upload of `localStorage` data so logs can be backed up or moved between phone and PC.
- [ ] **Pain & Swelling Trend Chart:** Simple inline SVG sparkline on the Track tab showing the last 14 days of left-foot pain/swelling.
- [ ] **PWA Manifest (`manifest.json`):** Add web app manifest + custom icon so Android Chrome offers native app install without third-party shortcut utilities.

### Low Priority (Nice to Have)
- [ ] **Rest Timer:** Built-in 60s / 90s / 30s hold countdown timer for short-foot holds and balance drills.
- [ ] **Weekly Adherence Summary:** Percentage of completed exercises per week (Mon–Sun).
