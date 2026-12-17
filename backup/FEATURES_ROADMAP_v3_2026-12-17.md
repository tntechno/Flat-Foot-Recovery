# Flat Foot Recovery App — Feature Roadmap & Backlog

Ideas and potential enhancements for `index.html` (`tntechno/Flat-Foot-Recovery`).

---

## Shipped (v3 — 2026-12-17 • All P1 Complete)
- [x] **Dynamic Phase-Aware Exercises:** Automatically switches workouts as dates move into Phase 2 (Jan 14), Phase 3 (Feb 11), and Phase 4 (Mar 11).
- [x] **Per-Day Weight/Note Snapshots:** Saves notes per date (`ffr_note_YYYY-MM-DD_<id>`) so read-only History preserves exact weights lifted on each past day.
- [x] **Clearance Preset Sync:** Selecting a Dec 21 surgeon clearance status automatically updates the top banner theme, guidance text, and daily safeguard cues.

## Shipped (v2 — 2026-12-17)
- [x] **Day Switcher Bar (`◀ Prev | Today | Next ▶`)** inside the Today tab
- [x] **Read-Only History Tab** listing all calendar days back to `Dec 17, 2026`
- [x] **Next 5 Days Preview** showing upcoming workouts inside the Today tab
- [x] **Swap Workout Days** (`Swap Day` dropdown + one-tap `Swap w/ Today` buttons)

---

## Planned / Potential Features
### P2 — Medium Priority (Reliability & Progress Tracking)
- [ ] **Export / Import Backup JSON:** One-tap download/upload of `localStorage` data so logs can be backed up or moved between phone and PC.
- [ ] **Pain & Swelling Trend Chart:** Lightweight 14-day sparkline chart on the Track tab showing left-foot pain/swelling trends.
- [ ] **PWA Manifest (`manifest.json`):** Add web app manifest + custom icon so Android Chrome offers native app install.

### P3 — Low Priority (Nice to Have)
- [ ] **Built-In Rest & Hold Timer:** 5s / 30s / 60s countdown timers for short-foot holds, balance drills, and wall sits.
- [ ] **Weekly Adherence Summary:** Completion percentage card at the top of the History tab.
- [ ] **Auto-Advance Check-In Prompt:** Highlight morning swelling check-in after Lower Strength or Long Ride days.
