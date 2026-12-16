# Publish the repo, public

**Date:** 2026-08-18
**Status:** decided

## Decision
`racecar-discipleship-framework` moves from loose files in `C:\dev` to a public GitHub repo (`trust-fullstop/racecar-discipleship-framework`).

## Why
Steve asked for it directly — git init, push, make public. This resolves open question #2 in the README ("does this stay a reading exercise, or become real?") on the reading-exercise side: the content is public, nothing is wired into a live Claude Code config.

## What shipped with it
- Vera pass caught two broken links before anything went out: a `ROSTER.md` reference with no file behind it, and a relative `../superteam` link that would 404 outside `C:\dev`. `ROSTER.md` got written; the Superteam link got de-linked.
- README status line and "what this is not (yet)" section updated to match reality.

## What this does not decide
- Open questions #1, #3, #4 in the README are still open — the fit-check, the Judas tone-check, and whether the outer ring gets named after the seventy-two.
- Whether this ever becomes real (actual agent files Claude Code loads) is a separate, unstarted build. Bee would need to blueprint how it coexists with Superteam first.
