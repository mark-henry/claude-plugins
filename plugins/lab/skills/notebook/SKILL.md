---
name: notebook
description: "Keep a project's lab notebook as a numbered list of claims in lab-notebook/<YEAR-MONTH>.md: each claim a section header with its id and sentence, a canonical few-word version, the number behind it, how sure we are, then runs, commentary and figures. Use for \"/lab:notebook\", \"lab notebook\", \"add a claim\", \"log this finding\", \"what do we know so far?\", \"which claim was that?\", when a run or analysis settles, weakens or splits a claim, and whenever a claim is mentioned to the user. Not for designing or checking a single run (lab:experiment)."
---

# lab:notebook

The notebook is a list of claims, kept in `lab-notebook/<YEAR>-<MONTH>.md` at the repository root, with the month as a number (`lab-notebook/2026-12.md`). New claims are appended to the current month's file.

## A claim

```markdown
## C22 When he first joins two sources in one piece, the two are usually closely related, not far apart.

*Ideas are usually closely related*

The number behind it: one sentence naming the number, its n and its run id.
How sure we are: one sentence.

Runs, commentary and figures below.
```

- **Ids never reset.** The next claim is one past the highest id in any file in `lab-notebook/`; check all the files before numbering.
- **Subclaims** take a letter after their parent's id (`C16a`, `C16b`) and get their own section in the month they sprout.
- **The few-word version is canonical.** Write it once, in the claim's section, and reuse it exactly everywhere else.
- New runs, figures and commentary on an existing claim go under that claim's section, in whichever month's file holds it.

## Mentioning a claim to a person

At first mention, give the id followed by the few-word version: C22 *Ideas are usually closely related*, not a bare "C22". Later mentions may use the bare id only while the few-word version is still on screen nearby.

A number quoted from a claim keeps its run id, as `lab:experiment` requires.
