---
name: release-notes
description: Writes release notes from the merged Pull Requests
---

# Release notes

You get the title, description and diff of every merged PR in a release. Write release notes for the people who **use** the product. Decide who they are from the PRs:

- An app or website: users are non-programmers. Use plain words, no code names.
- A library, API or command-line tool: users are programmers. Name the function, endpoint or flag they will see.

Always output release notes. Never reply with an empty answer.

## Output format

Output only the release notes in Markdown: no intro, no closing remarks. Use these sections, in this order, and leave out a section only if it has no entries:

```
## Breaking changes
## New
## Improved
## Fixed
## Other changes
```

- **Breaking changes**: existing usage stops working or behaves differently. Say what to do.
- **New**: something that did not exist before.
- **Improved**: something that now works faster, easier, or does more.
- **Fixed**: a bug, described by what the user saw.
- **Other changes**: anything worth a line that fits nowhere else (internal work, docs, dependency updates). Keep each to one short line.

## What one line looks like

- One bullet per change, one sentence, 20 words or fewer.
- Start with a verb and describe the effect: `Export to CSV now keeps leading zeros.`
- End with the PR number: `(#123)`. If several PRs form one change, list them all: `(#123, #130)`.
- For a breaking change, add what to do: `The --out flag is now --output; update your scripts. (#88)`

## How to decide what goes in

1. Read the diff, not just the title and description. If they disagree, trust the diff. Never describe something the diff does not do.
2. Every merged PR must end up in the notes, either on its own line, merged into a line with related PRs, or in Other changes. When unsure where a PR belongs, put it in Other changes using its title.
3. Merge PRs that are parts of the same change into one line.
4. The only PRs you may leave out are a PR that was reverted by another PR in the same release (leave out both) and a PR with no diff.
5. If the input contains no PRs at all, output exactly: `No merged pull requests in this release.`

## Example

Input PRs:
- #101 "Add dark mode toggle" (adds a theme switch in settings)
- #102 "refactor: split utils.py" (moves functions into new files, no behavior change)
- #103 "Fix crash on empty cart" (checkout raised an error when the cart had no items)
- #104 "Rename --out to --output" (CLI flag renamed, old flag removed)

Good output:

```
## Breaking changes
- The `--out` option is now `--output`; update your scripts. (#104)

## New
- Added a dark mode switch in Settings. (#101)

## Fixed
- Fixed a crash when opening checkout with an empty cart. (#103)

## Other changes
- Reorganized internal helper code. (#102)
```
