# Critic review, round 1 (simulated run)

**Verdict:** FAIL
**Citations checked:** 23 verified, 0 wrong, 2 missing (25 `file:line` references in section 4; policy references checked separately). No secret value appeared in the ADR.

## MUST FIX (all applied in the current `adr.md`)
1. Row 7 cited `sendMessage.js:11-16`, but the file has 13 lines. The send is at line 9 and the log-only chain at 10-11. `orders.js:71-72` was only partly right: the `await Promise.all([` is on line 70 and the "non-blocking" comment on line 68. Re-cited as `orders.js:68-79` and `sendMessage.js:9-11`.
2. Row 11 (`express-session` not in `package.json`) had no line spec. Re-written as NOT FOUND with where it was searched.
3. "A … is already working (as far as the repo shows)" contradicted row 11 (the committed `index.js` is not valid JavaScript). Relabelled as an ASSUMPTION.
4. "Medium confidence for do-not-migrate-now" was unsupported when all lenses said low and the context form was empty. Changed to low throughout.
5. The "B floor USD 150-350" trigger used the medium-load figure. Reworded; B's small-load floor is about USD 50-100 (ESTIMATE).
6. The Vercel-vs-Render host ambiguity (OAuth callbacks name `onrender.com`) was ignored. Added an ASSUMPTION, an open question and a note under options.

## SHOULD FIX
Applied: 1 (route path cites), 2 (logging library search), 3 (`httpOnly:false` cite, no rate limiting or hardening in Not found), 4 (precise note on embedded line numbers and duplicated lines 140-143), 5 (`package.json:8`), 6 (MongoDB and Redis policy gaps), 7 (invented organisation name removed), 9 (excluded options noted), 10 ("non-blocking" comment mentioned), 11 (vendor-knowledge assumption), plus labelling of unlabelled estimates.
Partly applied: 8 (the equal B and C cost score is now explained, but the lens outputs themselves were not stored).
Not applied: 12 (specialist outputs not stored in the Appendix, so the key-reasons text could not be checked against them).

## Verified well
All 25 section 4 references were opened and all but the two above supported their claims; the table scores matched the lens scores; conflicts were surfaced and not averaged; "Not found" claims held; policy citations exist and say what is claimed; the secret was reported by location and type only; the recommendation is scoped as advisory and as "not to migrate yet".
