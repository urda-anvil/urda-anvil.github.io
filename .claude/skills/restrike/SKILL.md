---
name: restrike
description: |
  Keep the model roster on the anvil site current when a vendor ships. Three
  cases: bump a model to its successor in place, add a new model or variant,
  and retire a model. The prompt is evidence, not a command: prose, one or
  more URLs, a pasted model switcher, or a screenshot. Each run derives the
  model, the vendor, and the action, then verifies the vendor doc page. It
  edits the Models page and the bookmarks page, sweeps for leftovers, stages
  the change, and lists the copies outside this repo.

  Do NOT fire when:
    - The change is to plans, ladders, or cost tables. Those are pricing
      edits.
    - The user wants the riff launchers, the vendor bash file, or the agy-ask
      skill edited. Those live outside this repo. Report them and stop.
    - The prompt has no vendor doc URL for an add or a bump. Ask for one.
    - The user wants a page redesign. This skill edits rows and links only.

  Example dispatches:
    - "/restrike looks like we have anvil updates <switcher> <news url>
      <docs url>" -> bump Gemini Flash from 3.7 to 3.8, effort from the
      switcher.
    - "/restrike openai shipped astra <docs url>" -> add an OpenAI row in
      both tables and a bookmark, then list the launcher as a follow-up.
    - "/restrike drop 3.7 flash, we are on 3.8 now" -> retire the rows and
      the bookmark, then sweep the CSS note and the riff example.
when_to_use:
    - new model on the Models page
    - bump the model on the anvil site
    - add a model row
    - retire a model
    - a vendor shipped a new version
    - looks like we have anvil updates
argument-hint: "<context, urls, pastes, refs>"
disable-model-invocation: true
user-invocable: true
allowed-tools:
    - Read
    - Grep
    - Glob
    - AskUserQuestion
    - WebFetch
    - Edit(/site/forge/models/index.html)
    - Edit(/site/forge/models/models.css)
    - Edit(/site/bookmarks/index.html)
    - Edit(/site/forge/balancing-the-anvil/index.html)
    - Edit(/.claude/skills/restrike/SKILL.md)
    - Bash(curl:*)
    - Bash(git status:*)
    - Bash(git diff:*)
    - Bash(git add:*)
    - Bash(git log:*)
disallowed-tools:
    - Write
    - NotebookEdit
    - Agent
model: inherit
---

# restrike Claude Skill

A smith restrikes a piece to true it up. This skill restrikes the model
roster on the anvil site when a vendor ships a new model, a new version, or
retires an old one. It edits three files in this repo. Step 6 allows one
plan note fix on the Balancing page. It reports the copies that live
elsewhere.

The user invokes this skill. It never fires on its own, because it edits
files and stages them. A typed `/restrike` is the go for those edits.

## Input

The prompt is context, not a command. It may hold prose, one or more URLs,
a pasted switcher, a screenshot, a doc excerpt, or a mix. Read all of it as
evidence, then derive three facts.

1. **The model.** The name as the vendor writes it, such as `Gemini 4
   Neon` or `GPT-6.2 Astra`. Take it from a doc page when one is present,
   else from the prose.
2. **The vendor.** Match the model to the vendor table. When the name
   matches no vendor, ask.
3. **The action.** One of bump, add, retire, or swap.
   - Bump: the evidence names the new model as the successor of a row that
     already exists on the Models page. A shared family word alone, such as
     `Flash`, is not enough. A new variant such as `Flash Lite` is an add.
   - Add: no existing row is the predecessor.
   - Retire: the prompt says to remove, drop, or retire a model.
   - Swap: an add and a retire in one run. The vendor names no successor,
     and the user decides that the new model takes the place of a row.
     Never choose a swap without that decision. Start as an add, report
     the evidence, and let the user call it.
   When the evidence supports more than one reading, ask. Do not guess.

When the prompt names no model at all, ask which model shipped. Never invent
one.

## Sources

The prompt usually carries one or more URLs, plus a pasted switcher or a
screenshot at times. Do not expect any one kind. Take every URL, classify
it by host, and pull the facts each kind can give.

| Kind | How to recognize it | What it supplies |
| --- | --- | --- |
| Vendor doc page | Host matches a doc URL pattern in the vendor table | The slug, the model id, any deprecation note for the predecessor |
| Gemini thinking page | The URL `https://aistudio.google.com/docs/thinking` | The Vendor Default effort for Google, from the Default Thinking column |
| Codex manifest | The local file `~/.codex/models_cache.json` | The Vendor Default effort for OpenAI, as `default_reasoning_level` on the entry for the slug |
| Google AI plans page | The URL `https://one.google.com/about/google-ai-plans/` | The plan gate of a Gemini model, for the Google row order |
| Antigravity models page | The URL `https://antigravity.google/docs/models` | Whether Antigravity serves the model, and on which plan |
| Vendor blog or changelog | The vendor's own host, not a doc path | Whether the predecessor stays supported, and the release date |
| Third-party news | Any other host, such as a news thread | The signal that a model shipped. Skip the fetch |
| Pasted switcher or screenshot | Text or image in the prompt | The harness columns, the Anvil Target effort the user runs, and the Vendor Default effort for Anthropic |

Each field has one source. There is no precedence to resolve between kinds.

| Field | Source | Fallback |
| --- | --- | --- |
| Slug and doc href | Vendor doc page | None. Ask for the doc URL |
| Vendor Default | Claude picker for Anthropic. Codex manifest for OpenAI. Gemini thinking page for Google | None. Ask when the source states no default |
| Anvil Target | Switcher or screenshot | The launcher line in bash_local, read only. Ask on an add with no switcher |
| Row position | The "Row order" section. Google AI plans page for a Google plan gate | Ask when the rule does not place the row |
| Harness columns | Switcher or screenshot | The predecessor row on a bump. Ask on an add |
| Predecessor status | Vendor blog or changelog | Replace in place, the precedent on this site |

Rules:

1. An add or a bump needs a vendor doc URL in the prompt. When there is
   none, ask for one. Never derive a slug, never search for one, and never
   build a URL from the pattern alone.
2. A retire needs no doc page. The existing href on the Models page is the
   identity of the model.
3. When the switcher and the launcher line disagree on the Anvil Target,
   report both values and ask. The user decides which side moves.
4. Never add a blog, a changelog, or a news URL to the bookmarks page. That
   page holds doc pages only.
5. The final report carries an evidence table. The site pages carry no
   provenance text.

## Vendor table

Each vendor has fixed constants on both pages. Use these values. Do not
guess a new one.

| Vendor | Doc URL pattern | Rail | Group class | Group label | Bookmarks group | Primary column |
| --- | --- | --- | --- | --- | --- | --- |
| Anthropic | `https://platform.claude.com/docs/en/models/<slug>/overview` | `--rail-anthropic` | `g-anthropic` | `Anthropic / Claude` | `Claude Models` | Claude |
| OpenAI | `https://developers.openai.com/api/docs/models/<slug>` | `--rail-openai` | `g-openai` | `OpenAI / GPT` | `OpenAI Platform Docs` | Codex |
| Google | `https://aistudio.google.com/docs/models/<slug>` | `--rail-google` | `g-google` | `Google / Gemini` | `Gemini API Docs` | Antigravity |

The pattern classifies a URL. It does not generate one. The slug comes from
the doc URL in the prompt.

Junie is the only secondary column. The Junie cell comes from the user: a
Junie picker screenshot, a pasted picker, or a plain statement. It is
secondary when the user shows or says that Junie lists the model. It is
unavailable when the user shows or says that Junie does not list the model,
or when the prompt gives no Junie evidence. On an add, never copy the Junie
cell from the sibling row.

The JetBrains group holds one row, Junie Lite. It is a tier, not a model
release, so the table above has no JetBrains row. Its primary column is
Junie. Its effort row reads `high by default` across three columns.
Its bookmark is `Junie Lite` under `Junie Docs`. When a run must change
this row, ask the user first.

## Row order

Each vendor group has a fixed order. The user set it. Use the same order in
the forge harness table, the forge effort table, and the bookmarks group.

| Vendor | Rule | Order today |
| --- | --- | --- |
| Anthropic | No stated rule. Keep the order on the page | Fable, Mythos, Opus, Sonnet, Haiku |
| OpenAI | By family, from the most capable to the cheapest | Astra, Sol, Terra, Luna |
| Google | By plan gate, with the most restricted plan first | Carbon, Neon, Hydrogen |

Rules:

1. Put a new row at its slot in the order. Do not put it at the end of the
   group by default.
2. A new version of a family takes the slot of that family.
3. For Google, read the plan gate from the Google AI plans page,
   `https://one.google.com/about/google-ai-plans/`. Ultra only goes above
   Pro, and Pro goes above Plus.
4. Never copy the order of a vendor docs page, a models index, or a picker.
5. When the rule does not place the row, ask. Two rows with one plan gate,
   and a new family, are examples.
6. When a run changes the order, update the "Order today" column in the
   same change.

## Where a model lives in this repo

Every model name appears in these places. A run touches each one that
applies. These three files are the only files this skill edits, apart from
the Balancing page fix in step 6.

1. **Forge harness table** in `site/forge/models/index.html`.
   One row per model. The row label is a link to the doc page. The primary
   cell carries a `marklabel` with the riff launcher name, such as
   `riff neon`. The form is `riff`, a space, and the launcher name.
2. **Forge effort table** in the same file. One row per model with three
   cells: Vendor Default, Anvil Target, and Change. The Change cell is one of
   three marks, each with visually hidden text:
   - unchanged: `movemark eq` with `=`.
   - raised: `movemark up` with the entity `&#10138;`.
   - lowered: `movemark down` with the entity `&#10136;`.
3. **Bookmarks link** in `site/bookmarks/index.html`. One entry under the
   vendor's bookmarks group, titled `<Model Name> Model`, with the doc URL.
   The row holds the URL two times: the `href`, and the visible text
   without the scheme. Change both.
4. **Riff example code block** at the bottom of the Models page. It names
   several launchers. A retire can leave a stale name here.
5. **CSS min-width note** in `site/forge/models/models.css`.
   The comment above `.datatable.grid` names the widest `marklabel` and its
   character count. A new launcher name longer than the one named there, or a
   retire of that one, makes the note wrong. Update the comment, and recheck
   the pixel math in it.

## Two couplings outside this repo

State both to the user on every add and on every bump that changes effort.

- **The marklabel names a launcher.** A new harness row implies a new riff
  launcher in the user's bash_local. Ask for the launcher name during an add.
  Do not edit the launcher. List it as a follow-up.
- **Anvil Target mirrors the launcher.** The effort table's Anvil Target
  must equal the effort flag on the launcher line. On a bump, read the
  launcher line in the user's bash_local, read only, and compare. Report a
  mismatch. On an add there is no launcher line yet, so do not look for one.

## Procedure

1. Check the working tree. Run `git status --short` and `git diff` on the
   three target files. When a target file already has changes, stop and
   report them. Do not edit on top of unrelated work.
2. For an add or a bump, verify the doc page. Run `curl -sIL` against the
   doc URL from the prompt. Require a 200 status and no cross-host redirect.
   When the page is missing, stop and report. For a retire, skip this step.
3. For an add or a bump, read the Vendor Default. The value is the default
   of the harness, not the default of the API. Anthropic runs through
   Claude Code. Take the default from the Claude picker in the prompt. The
   Anthropic doc page states the API default, which can differ from the
   Claude Code default. Do not use it. Google states the default on the
   Gemini thinking page, in the Default Thinking column. Fetch it with
   WebFetch. The Google model doc page states no default. OpenAI runs
   through Codex, and Codex ships its own default for each model. Read
   `default_reasoning_level` for the slug in `~/.codex/models_cache.json`.
   The OpenAI API doc page states the API default, which can differ from
   the Codex default. Do not use it. When the source states no default,
   the prompt holds no picker, or the manifest has no entry for the slug,
   ask. Do not infer one.
4. Decide the open values. Ask the user with one AskUserQuestion call when
   any of these is open. Batch the questions.
   - Bump: replace the predecessor row in place, or add a row and keep it.
   - Bump or add: the Anvil Target, when no switcher is in the prompt.
     For Anthropic, propose one level above the Vendor Default. The user
     decides.
   - Add: the riff launcher name for the marklabel, and the harness columns.
   The interview ends the turn that carried the tool grants. The next edit
   may prompt for permission once. That is expected.
5. Edit the pages.
   - Bump: compare every field of the predecessor row against the new
     evidence. Change the name and the href in both forge rows and in the
     bookmarks entry. Change the Vendor Default, the Anvil Target, the Change
     mark, and its hidden text when the evidence moved them. Change the
     harness cells when the switcher moved them.
   - Add: copy the nearest sibling row in each table and the nearest
     bookmark entry, then set the name, the href, the marklabel, the harness
     cells, and the effort cells.
   - Retire: remove both forge rows and the bookmark entry. Then check the
     riff example block and the CSS note for the retired name.
   - Swap: write the new model into the slot of the retired row. Set every
     field as on an add, and take none from the retired row. Then do the
     checks of a retire.
6. Sweep the site for the old name and the old slug with Grep. A retire, and
   a bump that replaced the predecessor, must leave zero hits under `site/`.
   An add sweeps for the new name and expects exactly the rows it wrote.
   When a hit is in plan, ladder, or
   cost content, do not edit it. Report the line, propose the smallest edit
   that removes the old name, and wait for the user's go. That content lives
   in `site/forge/balancing-the-anvil/index.html`. Edit that file only for
   the proposed line, and only after the go. When that file already has
   changes, report them and do not edit it.
7. Sweep the follow-up paths below with Grep, read only. Report each file
   with one status: current, stale, or missing.
8. Run `git diff` and confirm the change is only the lines you meant. Stage
   the edited files with `git add`, by exact path. Then run
   `git diff --cached` and confirm the index holds only those lines.
9. Print the evidence table, the follow-up list, and the commit line. Do not
   run `git commit`.

## Evidence table

End every run with this table. Name the URL or the prompt element each value
came from.

| Field | Written value | Source |
| --- | --- | --- |
| Slug and href | | vendor doc URL |
| Vendor Default | | Claude picker, the Codex manifest path, or the Gemini thinking page |
| Anvil Target | | switcher, screenshot, or launcher line |
| Harness columns | | switcher, screenshot, or predecessor row |

## Commit convention

Match the repo's git log.

- Bump and add: `Track <Model Name>`.
- Retire: `Retire <Model Name>`.
- Swap: `Track <New Model Name>, retire <Old Model Name>`.

## Follow-ups outside this repo

These files also name models. The skill reads them for the sweep in step 7
and never edits them. Reads under the home directory can need a sandbox
grant. When a read is refused, report that and move on.

- `~/.bash_local`: the riff launchers and their comment table.
- `~/dev/urda/anvil/vendor/urda.bash/bash_local_adds.sh`: the source copy of
  the launchers. The live bash_local must match it from the function block
  down.
- `~/.claude/skills/agy-ask/SKILL.md`: the live model tier table.
- `~/dev/urda/anvil/claude/skills/agy-ask/SKILL.md`: the source copy of the
  agy-ask skill. The live copy must match it.

Keep this list current. When the prompt or a swept file names another copy
outside this repo, append that path here in the same change. When a listed
file no longer exists, remove it and say so.

## Refusal rules

- Never derive, search for, or invent a doc URL or a slug. Ask instead.
- Never edit a file outside the three named in this skill. Report and stop.
  The one exception is the Balancing page edit that step 6 allows.
- In this skill file, change only the "Order today" column and the
  follow-up list. Change nothing else in it.
- Never run `git commit` or `git push`. The user commits.
- Never change plan, ladder, or cost content on the Balancing page without the
  user's go. A typed `/restrike` is not that go. Step 6 says when to ask.
- Never edit on top of an unrelated change in a target file.
- Annotation prose on the site states the fact. No metaphors, no punchlines.
