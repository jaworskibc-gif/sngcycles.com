# SNG Cycles — Session Continuity Log

Purpose: running state so a new session (crash recovery, local session,
cloud session) can pick up without re-deriving everything from scratch.

---

## 2026-11-27 — status snapshot

### GitHub write access
- FIXED as of this commit — push_files now works on `master`. Earlier in
  this conversation (2026-08-10) it was blocked with 403 "Resource not
  accessible by integration." If it breaks again, check the GitHub App
  installation's repo/permission scope first.

### SNG 270E vs Surron Light Bee X comparison artifact
- Live at: https://claude.ai/artifact/Q5UZ3GkLMdL9vyLTASoV73
- Both bikes are real photos (SNG 520E isolated from a hero-drop promo
  render; Surron LBX pulled from this session's own chat history).
- Photo frame widths are proportionally scaled to real wheelbase
  (measured axle-to-axle pixels per photo, not just set equal) — SNG
  58in vs Surron 49.4in wheelbase.
- Panel order matches table column order: SNG left, Surron right.
- Spec table: wheelbase, seat height, weight (202 lb SNG / ~130 lb
  Surron), ground clearance, peak power (71 hp SNG / ~13.4 hp Surron),
  street-legal status (US-inspected + VIN-stamped SNG / off-road-only
  stock Surron).
- 270E and 520E are the same chassis — differ only in motor/controller
  tune (270E ~27kW, 520E ~52-53kW) — both panel label and table header
  updated to "520E" to match the photo in use.
- Known gotcha hit twice this session: regex-based HTML surgery on this
  file can silently drop a closing `</div>` (non-greedy regex stops at
  the FIRST qualifying `</div>\s*</div>` pair, not the intended one).
  Always verify `div open count == div close count` before publishing
  after any structural edit, not just content/CSS edits.

### Founder bio content
- Captured separately in `FOUNDER_BIO_NOTES.md` (committed this same
  session) — NOT folded into the comparison chart on purpose. Ready for
  a future Founder/About page.

### Other known open threads (from 2026-08-10, likely stale — verify)
- Supabase command-hub chat bot: code existed on `main` branch (Aug 7),
  never deployed, absent from `master`. User said the old plan was "too
  congested" and didn't want it ported as-is — scope for a leaner version
  was never finalized. Re-check before resuming.
- Hero merch drop (5 SKUs): was blocked on exact Printful source files
  for 4 of 5 products per `HERO_BUILD_NEXT_STEPS.md`. Status unverified
  this session.
- Shopify connector: was disconnected mid-session on 2026-08-10, never
  confirmed reconnected or used.
