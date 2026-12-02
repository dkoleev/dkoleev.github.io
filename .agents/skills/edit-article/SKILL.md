---
name: edit-article
description: Edit a technical article in two stages, first with no-ai-slop, then with a two-pass humanizer audit, and report a short diff for checking technical accuracy. Use to clean up generated or drafted articles in any repository.
disable-model-invocation: true
---

# Edit Article

Edit one article file in two stages, show both results, and report a diff the author can check for technical accuracy.

## 1. Check inputs

1. Take the article path from the arguments. If none is given, ask for it.
2. Both companion skills must be installed: `no-ai-slop` and `humanizer`. If either is missing, stop and print the install commands from the README (`npx skills add petergyang/no-ai-slop --skill no-ai-slop`, `npx skills add blader/humanizer`). Do not edit without them.
3. If the file is tracked by Git, the diff in step 5 comes from `git diff`. Otherwise copy the original to a temp directory first.

## 2. Build the protected list

Never change:

- fenced code blocks and inline code
- URLs, front matter, file names, commands, versions, numbers, and quotations
- any term defined in the target repository's `GLOSSARY.md`, `AGENTS.md`, or `CLAUDE.md` (read them if present)
- any term you are unsure about: leave it as is and list it in the final report

## 3. Stage 1: no-ai-slop

Apply the `no-ai-slop` skill in edit mode. Remove cliches, binary contrasts ("not X but Y"), introductory filler, triples of epithets, and grand conclusions. Keep the protected list intact.

Show the full text after this stage.

## 4. Stage 2: humanizer

Apply the `humanizer` skill to the stage 1 text in two passes:

1. Rewrite: check rhythm and coherence, and fix leftover dryness and template phrasing.
2. Audit: reread the result, find remaining AI tells, and fix them.

Keep a neutral engineering tone: no chumminess, no jokes added. Never invent facts, numbers, examples, or claims. If a sentence cannot be improved without adding information, leave it.

Show the full text after this stage, then write it to the file.

## 5. Report

Write the report in English, whatever the article's language. The article itself stays in its own language and is not translated.

- **Changes that touch meaning:** a list of `before -> after` for every edit that alters a claim, number, name, scope, or causal link, or that deletes a sentence carrying information.
- **Style-only edits:** one line summarising them.
- **Left untouched on doubt:** terms or passages you kept because you were unsure.

Point to `git diff <path>` for the full diff. Do not commit.
