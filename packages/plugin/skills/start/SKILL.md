---
name: start
description: Set up DevGym once on this machine. Asks whether the developer works on backend, frontend or both, saves it, checks their git email, and says what now runs on its own. Use when the user runs /start, has just installed DevGym, or asks how to set it up or get started.
argument-hint: "[backend | frontend | both]"
---

# Start

DevGym is set up **once per machine**, not once per repository. After this, every repository where the developer
opens Claude Code is read on its own.

Argument: `$ARGUMENTS`

All tools below are on the `devgym` MCP server.

## Step 1: Pick the tracks

Call `grow_status`. If its `tracks` is not empty and no argument was given, say which tracks are saved and ask if they
want to change them. If not, go to Step 3.

If the argument is `backend`, `frontend` or `both`, use it. Otherwise ask once:
"Do you work on backend, frontend, or both?"

Call `set_grow_tracks` with the answer (`both` means `["backend", "frontend"]`).
If it fails, show the error and stop.

## Step 2: First read

Call `grow_status` again. With tracks saved, it reads this repository's commits for the first time.

- If `catch_up.note` says no git `user.email` is set, tell the developer to set it with
  `git config --global user.email "<the email they commit with>"`, then run `/devgym:start` again. Stop here.
- If they also commit with another email (for example a work and a personal one), they can say so: call
  `set_grow_tracks` again with the same tracks and `extra_emails`.
- If `catch_up.note` says this folder is not a git repo, say Grow will read commits once they open Claude Code in one.

Do not show the full report here. That is what `/devgym:grow` is for.

## Step 3: Say what is on

Tell the developer, in a short list:

- **Tracks saved:** the tracks, on this machine only.
- **Runs on its own now:** in every git repository they open Claude Code in, DevGym reads their commits in the
  background (older ones too, in batches, if `history_scan.more_left` is true). It also notes which lines **Claude**
  wrote, so it can tell them apart from the developer's own lines.
- **Questions:** when questions about their code are waiting, Claude mentions it once a day.
- **What to run:** `/devgym:grow` to see their level, the plan, and answer questions. `/devgym:track <ticket-id>` while
  coding a ticket, so its decisions are logged.

End with one line: everything stays in one file on this machine and is never sent anywhere.

## Rules

- Never say a level here. Only `/devgym:grow` shows levels, from what the server returns.
