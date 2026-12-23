# AI Architecture Reactor

A single-page tool for designing AI projects with a client, top-down. It has four tabs of planning questions, answered in this order: Arch Pro (strategy), Arch (how it is built), Dev Pro (how it runs in production) and Dev (what the developer settles to build, connect, test and ship it). Each client project is a JSON file that the user loads and saves by hand.

No build, no dependencies, no backend. Keep it that way: vanilla JS and CSS inside `index.html`, and it must still work when opened from disk.

## Files

- `index.html`: CSS, markup, seed data and script, in that order.
- `projects/*.json`: one file per client project. Users open these with **Load JSON**.
- `.github/workflows/static.yml`: a push to `main` publishes **every file in the repo** to GitHub Pages.

## Reading the code cheaply

- IMPORTANT: never read all of `index.html`. The single line that starts with `<script type="application/json" id="seed">` holds about 400 KB of data. Grep for a function name, then read a line range.
- Cut long lines when searching: `grep -n "openLink" index.html | cut -c1-200`.
- Query JSON with a short script instead of reading the file. Project files run to thousands of lines.

## Data model

| | Arch Pro (`pro`) | Arch (`fnd`) | Dev Pro (`dev`) | Dev (`dfn`) |
|---|---|---|---|---|
| Questions | `framework` | `foundations.framework` | `devpro.framework` | `devfnd.framework` |
| Answers | `requirements[].layers` | `requirements[].foundations.layers` | `requirements[].devpro.layers` | `requirements[].devfnd.layers` |
| IDs | `L01.1` | `FL01.1` | `DL01.1` | `DFL01.1` |
| Course refs | `M1`-`M5` (number) | `F1`-`F7` | `D1`-`D8` | `DF1`-`DF5` |

- `TABS` in the script lists the tabs. `tabOf(id)` gives the tab a decision ID belongs to.
- The tabs are independent. Go through `FW()`, `answers()`, `lov()` and `dov()`; never write one tab's answers from the other.
- Links between tabs are stored once, on the later tab's question, and point to the earlier one: `pro: [{id, why}]` on Arch, `up: [{id, why}]` on Dev Pro (Arch Pro and Arch IDs) and on Dev (Arch Pro, Arch and Dev Pro IDs). The earlier side is derived (`upLinks`, `downLinks`). Both sides are read-only.
- In a Dev `src`, `s` is the course's own section number and `l` the lesson title.
- In a Dev Pro `src`, `s` is the lesson order within the course (`03`) or a public reading listed on the course path (`R1`). The path itself numbers nothing.
- Each framework exists in two places: the seed in `index.html` and every project file. Change both, and raise that tab's `meta.frameworkVersion` in the seed so older files are offered the update on load.
- IDs are permanent, because answers and links point to them. Append new questions; don't renumber.
- `choice` stores the full option text. If you reword an option, update every saved `choice` that uses it.
- `status` is `decided`, `open`, `risk` or `na`.
- `requirements[].amendments` is shared by all tabs, so a new amendment can change answers in any tab.

## Rules

- Pass all text that comes from JSON through `esc()` before it goes into `innerHTML`. Project files are untrusted input.
- After changing data in code, call `markDirty()`, which saves the draft. Then call `renderMainOnly()`, or `render()` if the header or side panel changes too.
- Don't rename the `architect-flow-*` localStorage keys. Users would lose unsaved drafts.
- Write project files as the app does: `JSON.stringify(data, null, 1)`, UTF-8, LF, no trailing newline. Anything else makes huge diffs.
- Edit data with a script that changes only the intended fields, then check the diff.
- Question text is paraphrased from Anthropic's courses. Never paste course text. Keep the `src` references (module, section, lesson) accurate.
- Check Claude model, API and pricing facts against the current docs before writing them into a question or answer. Record corrections to course advice in the question's `note`.

## Checking a change

Run this after every edit. It checks the script's syntax and that project frameworks match the seed:

```
node -e "const fs=require('fs'),h=fs.readFileSync('index.html','utf8'),J=JSON.stringify;new Function(h.slice(h.lastIndexOf('<script>')+8,h.lastIndexOf('</script>')));const s=JSON.parse(h.split('id=\x22seed\x22>')[1].split('</script>')[0]);for(const f of fs.readdirSync('projects')){const p=JSON.parse(fs.readFileSync('projects/'+f,'utf8'));console.log(f,J(p.framework)===J(s.framework)&&J(p.foundations.framework)===J(s.foundations.framework)&&J(p.devfnd.framework)===J(s.devfnd.framework)&&J(p.devpro.framework)===J(s.devpro.framework)?'OK':'FRAMEWORK DIFFERS')}"
```

For UI changes, also run `python -m http.server 8791 --bind 127.0.0.1` and check in a browser: load a project, switch tabs, follow a link and come back, edit, save and reload. Test at phone width too (the layout changes at 1000px).

## Git

- Never push or merge to `main` unless asked: it goes live straight away. Work on a branch.
- Everything here becomes public, including `projects/` and this file. Never commit real client names, confidential details or course downloads. ACME Consulting is a made-up example.
