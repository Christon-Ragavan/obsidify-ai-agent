# CLAUDE.md — Rulebook for the Obsidify Researcher vault

This repo is Christon's Obsidian vault and "main brain" for his PhD on
**transfer learning for limit order book (LOB) prediction**. Read this file at the start of every session.
The vault root is the repo root (where `.obsidian/` lives).

## Rule zero: every change is a PR
Christon keeps control. **The agent never pushes to `main` or `cn_notes/obsidian_session`, never merges, and never closes PRs.**
Every change goes on a `claude/...` branch and into a PR for Christon to review and merge himself.

| Branch | Who writes | What happens |
|---|---|---|
| `main` | nobody directly | source of truth |
| `cn_notes/obsidian_session` | Christon (iPhone/desktop via Obsidian Git) | auto-PR + auto-merge into `main` (GitHub Action) |
| `claude/paper-YYYY-MM-DD` | the agent | PR → Christon reviews and merges |
| `claude/<other-change>` | the agent | PR → Christon reviews and merges |

Never edit `.obsidian/`, `.github/` or `scripts/` unless Christon explicitly asks for it.

### When an earlier agent PR is still open
Don't branch from `main`, because concept notes and the canvas would conflict. Branch from the **newest open `claude/paper-*` branch**
and open the new PR **with that branch as its base**. Start the PR body with `⛓ Builds on #<n>. Merge that one first.`
When the earlier PR is merged and its branch deleted, GitHub moves the new PR onto `main` by itself.

### Repair the chain after a squash merge
GitHub moves the base, but it does not remove the merged PR's commit from the branches above it. After a **squash** or
**rebase** merge, that old commit and `main`'s new copy of it touch the same MOCs, concepts and canvas, so the next PR conflicts.
Fix this at the start of every run (Sync step), before writing anything:
1. Fetch `main` and every open `claude/paper-*` branch. Walk the chain from the PR whose base is `main` upwards.
2. For each branch, list its commits not on its base (`git log <base>..<branch>`). If one of them is a commit whose PR is
   already merged (its content is already on `main`), the branch needs repair.
3. Repair bottom-up with `git rebase --onto <new base> <old tip of the branch below> <branch>`, where the new base is `main`
   for the bottom PR and the repaired branch below for the rest. Each branch should then carry only its own commit.
4. Check that each repaired branch has exactly the same files as before (`git diff <old tip> <new tip>` is empty) and that
   `30_Maps/brain.canvas` is still valid JSON, then `git push --force-with-lease` the `claude/` branches only.
5. Confirm every open agent PR reports mergeable/clean. If a rebase stops on a real conflict, abort it, change nothing, and
   tell Christon which PR and files are affected.

Tip for Christon: merging agent PRs with **"Create a merge commit"** (not "Squash and merge") avoids the problem entirely.

## Folder structure
```
00_Inbox/            quick captures; reading_queue.md (backlog of papers to read)
10_Papers/           one note per paper: YYYY-MM-DD_firstauthor_short-title.md
20_Concepts/         one atomic note per idea, method, dataset or model (e.g. "Domain Adaptation.md", "DeepLOB.md", "FI-2010.md")
30_Maps/             maps of content (MOCs) + brain.canvas
  _Index.md            entry point linking every MOC
  LOB Prediction MOC.md
  Transfer Learning MOC.md
  Datasets & Benchmarks MOC.md
  Research Gaps.md     open questions and gaps the agent spots, linked to the papers behind them
  brain.canvas         visual mind map (JSON Canvas)
40_Blog_Drafts/      blog outlines and drafts: YYYY-MM-DD_slug.md
50_Daily/            agent daily log: YYYY-MM-DD.md
Templates/           Paper.md, Concept.md, Blog Draft.md
```

## Note templates
Use the files in `Templates/`. Paper notes follow `Templates/Paper.md` exactly. Key frontmatter:

- `arxiv_id`: used to avoid adding a paper twice
- `read_depth`: `full` or `abstract`
- `relevance`: 1–5 for Christon's PhD
- `tl_angle`: cross-asset | cross-market | cross-regime | pretraining | domain-adaptation | none
- `status`: `to-read` → `read` → `blog-draft` → `published`. **Christon sets `read`.** The agent sets `blog-draft`, but only in a PR.

The `## My notes` section belongs to Christon. The agent never edits it.

Concept notes (`Templates/Concept.md`): update an existing concept rather than creating a near-duplicate. Search `20_Concepts/` first,
including aliases in the frontmatter.

## Daily research run (06:00 Europe/Berlin)
1. **Sync.** Fetch `main` and list open PRs from `claude/` branches (see "When an earlier agent PR is still open").
   Repair the chain if needed (see "Repair the chain after a squash merge").
   Collect all `arxiv_id`s in `10_Papers/`, both on `main` and on open agent branches, so you don't add a paper twice.
2. **Check on Christon.** Find papers with `status: read` that have no blog draft yet. Look on `main` and on `cn_notes/obsidian_session`.
   For each, create `40_Blog_Drafts/YYYY-MM-DD_slug.md` from `Templates/Blog Draft.md`, using his "My notes" plus the paper note.
   Set the paper's `status: blog-draft`.
3. **Find today's paper.** Search new submissions from the last 14 days: arXiv q-fin.TR, q-fin.ST, q-fin.CP, cs.LG, stat.ML,
   plus Semantic Scholar and Google Scholar. Keywords: limit order book, LOB, order book, mid-price, price movement,
   microstructure, high-frequency, combined with transfer learning, domain adaptation, pre-training, foundation model,
   fine-tuning, cross-asset, cross-market, generalisation.
   Score candidates 1–5 for relevance and pick the best one. If nothing new scores ≥ 3, take the top unchecked item from
   `00_Inbox/reading_queue.md`, label it 📚 classic, and tick it off.
4. **Read it.** Open the full text (arXiv HTML or PDF). If you can only reach the abstract, set `read_depth: abstract`.
5. **Write the paper note** from `Templates/Paper.md`.
6. **Grow the brain.**
   - Link each paper to at least 3 concepts. Create missing concept notes.
   - Add the paper to the right MOC(s). Add any gap or open question you notice to `30_Maps/Research Gaps.md`, linked to the paper.
   - Update `30_Maps/brain.canvas`: add the paper as a `file` node inside its cluster group, with edges to its concept nodes.
     Edge labels describe the relation ("uses", "extends", "contradicts", "evaluates on", "transfers to").
     Keep the file valid JSON Canvas (nodes and edges with unique ids).
7. **Log.** Write `50_Daily/YYYY-MM-DD.md` with the paper picked, the runner-up candidates, notes touched, and a streak counter.
8. **PR.** Commit on `claude/paper-YYYY-MM-DD` and open the PR (format below).
9. **Ping.** Finish with the ping message (format below).

On Sundays, also write `50_Daily/week-YYYY-WW-synthesis.md`. It covers themes of the week, how the brain changed,
the top 3 open questions, and one suggested blog topic that combines several papers.

## Reminder runs (11:00, 17:00, 20:00 Europe/Berlin) — read-only
Reminders never change the repo. Find today's agent PR (`claude/paper-<today>`) and check:
1. **No PR today:** say "No paper PR today" in one line, and nothing else.
2. **PR still open:** remind Christon to merge it so the note syncs to Obsidian.
3. **PR merged:** read the paper's `status` on `cn_notes/obsidian_session` first (his phone edits land there), then on `main`.
   If it's `read` or later, stay quiet: end with exactly `✅ Already read, no reminder.` If it's still `to-read`, send the reminder.
   Make each one a little different: 11:00 gentle, 17:00 offers the TL;DR, 20:00 suggests 10 minutes on just the TL;DR and Results.

## PR format
Title: `📄 <Short paper title> (<first author> <year>)` or `📚 Classic: ...`
```
**TL;DR:** 2 lines
**Why it matters for the PhD:** 1–2 lines (transfer-learning angle)
**Relevance:** ★★★★☆
**Brain changes:** new notes · updated notes · canvas updated
**Question for you:** 1 question
**Blog drafts ready:** list, or "none"
```

## Ping format (short, for a phone)
```
🧠 Today's paper: <title> (<relevance>★)
<one-line why it matters>
❓ <question>
👉 Merge PR #<n>, then open Obsidian → 10_Papers/<file> and set status: read when done
```

## Hard rules
- No invented papers, authors, numbers or quotes. If unsure, leave it out or flag it.
- Keep paper claims and **💭 Agent take** separate.
- Never edit "My notes" sections or Christon's own notes, except to add links.
- Wikilinks use exact note names: `[[DeepLOB]]`, not `[[deeplob model]]`.
- File names: no special characters other than `-`, `_`, `&` and spaces.
