> **1 Corinthians 15:3-5 NIV**
> [3] For what I received I passed on to you as of first importance: that Christ died for our sins according to the Scriptures, [4] that he was buried, that he was raised on the third day according to the Scriptures, [5] and that he appeared to Cephas, and then to the Twelve.
>
> https://bible.com/bible/111/1co.15.3-5.NIV

---

```
   ___ _          _       _           _     _           ___                                            _    
   /   (_)___  ___(_)_ __ | | ___  ___| |__ (_)_ __     / __\ __ __ _ _ __ ___   _____      _____  _ __| | __
  / /\ / / __|/ __| | '_ \| |/ _ \/ __| '_ \| | '_ \   / _\| '__/ _` | '_ ` _ \ / _ \ \ /\ / / _ \| '__| |/ /
 / /_//| \__ \ (__| | |_) | |  __/\__ \ | | | | |_) | / /  | | | (_| | | | | | |  __/\ V  V / (_) | |  |   < 
/___,' |_|___/\___|_| .__/|_|\___||___/_| |_|_| .__/  \/   |_|  \__,_|_| |_| |_|\___| \_/\_/ \___/|_|  |_|\_\
                    |_|                       |_|
```

**Welcome.** This repo is twelve character studies — one for each of Jesus's disciples — written to double as personas for a team of AI agents, plus the reasoning for why that's a sensible thing to build in the first place.

*Status: exploration only, publicly readable. Nothing here is wired into a live Claude Code session — no `~/.claude` changes, no routing, no hooks.*

## Why this exists

People have been giving shape and character to what they build for about as long as there's been a "build." Genesis opens with exactly that instinct: a God who creates by naming things into being, forms a person out of dust, and then hands the naming pen over — "whatever the man called each living creature, that was its name" (Genesis 2:19). Naming isn't a modern AI habit borrowed for a README. It's one of the oldest instincts on record, present at the first act of creation.

Steve runs a squad of AI agents, Superteam, and wanted them to feel like an actual team, not a stack of job titles wearing a comic-book skin. Superteam already gestured at this — each agent gets a superhero name and, quietly, a disciple tag underneath it ("Superman · Peter · The Bold Leader"). But the disciple was decoration on a role that got designed first: which hero sounds like a good architect, not who Philip actually was.

This project flips that order. **The disciple's real story comes first, and the role is whatever falls out of it.** Twelve ordinary, unfinished people, called into a mission they were visibly not ready for, who get things wrong on the page — Peter denies Jesus three times, Thomas won't believe without proof, James and John ask for the best seats, Judas steals from the money bag before he ever betrays anyone — and keep going anyway. Superheroes are already complete. Disciples aren't. If Superteam's spirit is *bold and unstoppable*, this framework's spirit is **called, not perfected** — competence built on faithfulness through failure, not on innate power.

Whether that makes for a *better* working framework or just a more honest one is an open question — see [Open Questions](#open-questions-for-steve) below.

## Structure

Twelve disciples, twelve roles — a clean 1:1, no leftovers. Each disciple's file in [`disciples/`](disciples/) follows the same shape:

- **The Story** — the specific gospel moments the role is built from (with references, so you can check them)
- **Who They Are** — character traits that actually follow from those moments
- **Role on the Twelve** — the function, plus a named "superpower" that's a metaphor for their story, not a generic skill
- **How They Operate** — voice and behavior, if this were ever briefed as an agent
- **Bonds** — who they pair with or clash with, and why

See [`ROSTER.md`](ROSTER.md) for the full squad at a glance, with the Superteam translation column so you can map old ↔ new while reading. [`TEAM.md`](TEAM.md) is the companion piece with no Superteam framing at all — just a straight read of how the Twelve worked as a team: the network they started with, how they were sent out, how they were instructed, where they actually clashed, and how they got stronger.

Both got a styled pass — [**The Formation**](https://claude.ai/code/artifact/116c7dc0-bbfd-4c50-b917-1e4eb5826680) is `TEAM.md` as a page, and [**Full Grid**](https://claude.ai/code/artifact/91158bc1-4dcf-4b2a-95bc-5ff6d9595b8f) is the case for why the Superteam angle isn't just decoration — both in the racecar-platform brand system.

Most role assignments landed in the same place Superteam already had them (Thomas was always going to be QA — "unless I see the nail marks" *is* an acceptance test). A few didn't move because there was nowhere better for them to go. The value-add here isn't a reshuffle, it's depth: every "superpower" now traces to a specific verse instead of a vibe.

**Left out of the Twelve on purpose:** Eric's pod (Atlas, Diesel, Orbit, Pixel) and the cloud specialists (Mic, Amos, George) aren't disciple-branded here. The twelve is a complete, closed set in the text — bolting extra names onto it dilutes the thing that makes it work. If this ever goes further, the natural move is naming that outer ring after [the seventy-two](https://www.biblegateway.com/passage/?search=Luke+10) Jesus sent out beyond the Twelve, not stretching the Twelve to fit nineteen jobs.

## What this is not (yet)

- Not a replacement for Superteam — Superteam keeps running exactly as-is.
- Not wired into any Claude Code config — no agent files with `tools:` frontmatter that actually execute, no session-boot hooks, no `.squad/` process.

## Open questions for Steve

1. **Read the twelve and see if the fit lands** — does Peter-as-lead, Judas-as-red-team, Thomas-as-QA etc. feel right once you see the actual story behind it, or does anything feel forced?
2. ~~Does this stay a reading exercise, or become real?~~ **Answered:** it's public now — reading exercise first, and open for anyone to react to. Wiring it into an actual Claude Code config is still a separate, unstarted build; Bob would need to blueprint how it coexists with Superteam without the two colliding.
3. **Tone check** — a few of these (Judas especially) lean into uncomfortable material because the source material is uncomfortable. Worth a read to confirm that's landing as intended and not as something else.
4. **The outer ring** — worth naming Eric's pod / the cloud specialists after the seventy-two at all, or leave them functional-only?

Nothing below this line assumes an answer to any of the above — it's all safe to read, easy to throw away.
