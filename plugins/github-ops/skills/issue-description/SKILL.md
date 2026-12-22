---
name: issue-description
description: Write or update a GitHub issue body as a short paragraph covering the problem, suspected cause and proposed fix, then a heading for each with the detail collapsed in details/summary blocks. Follows the repo's issue template where there is one. Use whenever you run gh issue create or gh issue edit --body.
---

Issues follow `pr-description` (opener visible, detail collapsed). The opener covers the problem, the suspected cause and the proposed fix.
Markup, attribution and `--body-file` rules are as in that skill.

```markdown
*From Sam: Plots in the Julia REPL pane are blank on Linux, so I asked for a shim.*

Plots in the Julia REPL pane show as blank boxes on Linux.
We are fairly sure MuxDisplay has no imgcat to hand the image to.
Shipping a small imgcat shim with the tmux config should fix it.

Related: #88

## Problem

Any plot in the REPL pane shows as an empty box.

<details>
<summary>Reproduction and evidence</summary>

...

</details>

## Cause

MuxDisplay calls `imgcat`, which is not installed on Linux.

<details>
<summary>What was checked</summary>

...

</details>

## Fix

Ship a shim with the tmux config.

<details>
<summary>Plan and options</summary>

...

</details>

Details drafted by Claude Opus 5.5.

This was opened by a bot. Please ping @seabbs for any questions.
```

- When seabbs directs the issue and gives a rough comment, put a cleaned-up short version of it as the first line of the body, in italics, as `*From Sam: ...*`. Keep their meaning and voice, fix typos and dictation noise, and do not add claims they did not make. Skip it if they gave no comment.
- Write the opener as a short paragraph in plain language, as short as it can be while still getting the reader up to speed. Say what goes wrong, what we think causes it and what we would do.
- Describe the problem as the symptom a person sees, not the code.
- Say how sure you are of the cause. Write "we do not know why yet" rather than guess.
- The fix can be "open, needs a decision on X".
- For a feature request, cover the need, the gap and the proposal instead.
- Look for issue templates first and use the headings of the one that fits, in place of Problem, Cause and Fix. They may come from the organisation's `.github` repo, so ask GitHub rather than looking in the repo: `gh api graphql -f query='{repository(owner:"OWNER",name:"REPO"){issueTemplates{name body}}}'`. The opener stays above the first heading.
- Without a template, give one `##` heading each for problem, cause and fix, and drop any that would be empty. Under each, leave a sentence or two visible that says something the opener does not, then one `<details>` block. Nest a further `<details>` only for long logs or traces.
- On a repo that is not ours, read its contributing guide and any `AGENTS.md`, and mark agent-written text the way they ask.
- Link the PR or post the issue came from, in the opener.
- `Related` links the issues or PRs a reader needs, such as the PR follow-up work came from.
- When the cause is confirmed, update the opener to say so.
- Short questions (e.g. the `repo-watch` issue) stay plain text.
