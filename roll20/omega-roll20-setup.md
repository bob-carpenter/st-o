# Star Trek: Omega — Roll20 Sheet

## Install

1. **Settings → Game Settings → Character Sheet Template → Custom**
2. Paste `omega-roll20.html` into the **HTML Layout** tab
3. Paste `omega-roll20.css` into the **CSS Styling** tab
4. Save, then **reload the game tab** (important — the roll template only registers on a fresh load)

Open a character and the sheet appears. Existing characters keep their attribute values.

---

## What was broken before

The old sheet asked for the dice pool with a query whose options contained
grouped-roll braces:

```
?{Dice pool|0 dice,{2d6}kl1|1,{1d6}kh1|...}
```

Roll20 closes a `?{ ... }` query at the **first `}` it finds**. That was the one
in `{2d6}`, so the query ended early and everything after it was dumped into chat
as literal text — which is exactly what the tooltip showed:

```
Rolling 0 dice - roll 2 keep LOWEST,{2d6kl1|1,{1d6}kh1|2,... = 0
```

The result was always 0 because no dice expression ever survived parsing.

**Confirmed against the official Blades in the Dark sheet**, which contains zero
grouped-roll braces anywhere in its dice expressions for exactly this reason.

---

## What changed

### Dice expressions have no braces

`3d6kh1` does the same job as `{3d6}kh1` and parses correctly everywhere.
Zero-dice rolls use `2d6kl1` — roll two, keep lowest.

### Rolls are one click

Position, Effect and Bonus dice are now **controls on the sheet**, not questions
asked at roll time. Set them once; every action button reads them.

- **Position** — Gather Info / Controlled / Risky / **Desperate**. Defaults to **Risky**.
- **Effect** — Limited / **Standard** / Great. Defaults to **Standard**.
- **Bonus dice** — one number covering push, assist, setup and gear. Defaults to 0.

Click **FIGHT** and it rolls `rating + bonus` immediately. No dialogs.

### The pool is computed

A sheet worker recalculates each action's dice pool whenever you change an action
dot or the bonus field, and handles the zero case automatically. If K'Vok has
FIGHT 2 and bonus 0, the button rolls `2d6kh1`. Set bonus to 1 and it rolls
`3d6kh1` with no further input.

### Outcomes are named

The chat card shows the kept die, the outcome in words (**SUCCESS** /
**PARTIAL SUCCESS** / **FAILURE**), the pool size, and the position and effect
in force.

### Gather Information

Added as the first position option. It isn't a position in the strict sense, but
flagging it tells the table there's no consequence on a miss, which is what you
wanted it to signal.

---

## Crits

Roll20 can't show "two or more 6s" on a kept-highest roll without Custom Roll
Parsing, and **CRP requires `"legacy": false` in a `sheet.json`** — which a sheet
pasted into Game Settings doesn't have. The official Blades sheet has that file;
yours can't.

So: on any 6 the card prints a reminder, and **hovering the number shows every
die rolled**. Two 6s there means a critical. Same check the official sheet
requires.

---

## Resist and Fortune

**RESIST: INSIGHT / PROWESS / RESOLVE** roll the attribute rating plus bonus dice,
and the card reminds you the stress cost is 6 minus the result.

**FORTUNE** is the one button that still asks — it has no character rating behind
it, so it prompts for a pool. That query is brace-free and parses correctly.

---

## Attribute ratings are automatic

Insight, Prowess and Resolve are recomputed as the number of actions in that
group with at least one dot, per the rules. The fields are read-only on purpose.

---

## The ship

The ship block is at the bottom of the same sheet — Roll20 allows only one custom
sheet per game. Make a character named `U.S.S. Enterprise`, fill in tier and the
four systems, ignore everything above it. Same for a shuttle: Tier 0, use the Hull
dropdown as its single harm track.

---

## If something still misbehaves

- **Rolls do nothing / show 0** — reload the game tab. The worker only runs on a
  fresh load, and without it `scan_n` and friends are empty.
- **A character made before this update rolls 0** — open the sheet once and change
  any action dot. That fires the worker and backfills the hidden attributes.
- **The chat card is unstyled** — the CSS didn't save, or the game wasn't reloaded.
