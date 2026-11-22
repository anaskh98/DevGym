---
name: grow
description: Show the developer's level on the backend or frontend ladder, built from their own commits and answers, and a personal growth plan with exercises on real spots in their code. Asks the developer why their code and the decisions logged on a ticket are the way they are, and saves the answers with a rating. Also runs interview drills, explains why an item has its state, and shows growth over time. With "open", opens the saved report in the browser. Use when the user runs /grow or /explain, asks for a growth plan, coaching, their level, what to study next, a drill, to see their growth report, finishes a ticket, or asks to be quizzed on or to explain the decisions in their work.
argument-hint: "[<ticket-id> | open | drill <item-id> | why <item-id> | history]"
---

# Grow

Grow is a private study guide for this developer. It shows where they stand on a ladder (junior, mid, senior,
staff) for each area, using evidence from **their own** code and answers, and what to do next to move up.
It is coaching, not a performance review, and it never leaves this machine.

**Plain code decides every state and level. You never set one, and never say a level the server did not return.**

Two things are kept apart, and you must keep them apart when you talk about them:

- **Proficiency**, the item's state: **Not seen** (nothing yet), **Not assessed** (some evidence, not enough to judge,
  and no sign of a gap), **Learning** (a real gap: an open fault, a weak answer or a failed drill), **Shown**, **Proven**.
- **Exposure** (none, low, medium, high): how much their work gave them a chance to use the skill.

Low exposure is **never** a weakness. Never call a Not assessed item a gap. A Shown item does not fall back because the
developer worked on other things.

All tools below are on the `devgym` MCP server.

Argument: `$ARGUMENTS`
Session id: `${CLAUDE_SESSION_ID}`

## `open`

Call `open_report`. Tell the developer the address it returned, in one line. Add that the page is served from
this machine only and stops when this Claude Code session ends. If the call fails, show the error and stop.

## No argument: status and plan

### Step 1: Status

Call `grow_status`.

- If `tracks` is empty, DevGym is not set up yet. Say to run `/devgym:start` first (once per machine) and stop.
- Show any `ladders[].warning` and the `catch_up.note` in one line each, if present.
- Show `text` exactly as returned, in a code block. Do not change it.
- If `history_scan.more_left` is true, say once that Grow is reading older commits in batches
  (`history_scan.remaining` left) and the picture will fill in over the next runs.
- If `repeats` is not empty, the same mistake came back on 3 or more tickets. Name the first one and say whether it is
  still coming back. A repeat that has not come back in 60 days is good news: say so.

### Step 2: The plan

For each frame in `focus` (at most 3):

1. If the frame has a `stack` but `stack_note` is null, write one short best-practice note for this item in that
   stack (1 to 3 plain lines, from the item's meaning and the stack's official docs, with one `https://` link to
   those docs) and save it with `save_stack_note`. Then use it.
2. Write the claim: one or two sentences on what the evidence shows and what the frame's `needs` says is missing.
   Describe the work, not the person. Then say why it matters, using the frame's `why_it_matters`.
3. Pick one `exercise_kind` from the frame's `exercise_kinds` that fits the gap. Not every exercise changes code:
   `implement`, `debug`, `review` (review a piece of their own code), `design_tradeoff` (write down a choice and its
   costs), `architecture`, `explain`.
4. Write one exercise of that kind the developer can finish in under an hour:
   - If the frame has a `spot`, the exercise is about that spot and **names its file**:
     "In `pay.ts`, `charge` has no rule for when to retry. Decide it, write it down, and be ready to explain why."
   - If there is no spot: for `design_tradeoff`, `architecture` or `explain`, a thinking exercise is fine; for the other
     kinds, tie it to **the next ticket**.
   - Use the stack note so it fits their stack. Use `study` topics only when the frame gives them (only for a gap).

Save all of them with one `save_growth_plan` call. Each focus area has `claim`, `evidence_ids` (the frame's
`evidence_ids`), `exercise`, `exercise_kind`, `item_id`, `ladder_id`, and `spot` and `stack` when the frame has them.
If the server refuses an area, read the reason and fix that part. Never pad evidence or make the exercise vague.

Then show, for each focus item: the item id and title, the claim, why it matters, the exercise and its kind, the stack
note with its link, and the study topics if there are any. If the server marked a claim tentative, say it rests on one
piece of evidence.

Say in one line that the plan is saved on this machine only.

### Step 3: Questions and drills

Questions come from two places. Offer at most 3 in all, in this order. The developer can say "later".

1. **This session's ticket.** Call `get_track` with the session id. If it has a `ticket_id`, call `list_decisions`
   with it, pick as in **Picking decisions** below, and ask as in **Asking about a decision**.
2. **Their code.** Then the `questions` from `grow_status`, as in **Asking a question** below.

If `drills_ready` is not empty, say which items are ready for a drill and how to start one:
`/devgym:grow drill <item-id>`.

Items that say "little chance in your work · drill available" can be assessed by a drill instead. Mention this once,
as an option, never as a gap.

## Asking a question

One question at a time:

1. Word one question from the question's `about`. Ask **why** the code is this way, or what would go wrong another
   way. Never give the answer away. Plain words, no code.
2. Call `ask_question` with the session id, the `question_id`, and the exact text, **right before** you ask it.
3. Ask it, and wait. The developer's next message is saved as the answer by a hook, word for word.
   You do not record it. If they reply "later" or "skip", the question is kept for next time: move on.
   If the reply was not really an answer (they changed the subject, or asked something without a question mark),
   call `release_answer` with the question id: the question goes back to the list. Never rate a non-answer.
   If the hook says the message was not saved because it looked like code, ask them to answer in plain words.
4. Call `rate_answer`:
   - `clear`: the real reason, and they know what the other way would cost.
   - `partial`: right but thin, or the trade-off is missing, or part is wrong.
   - `not_yet`: they cannot say why, or the reason is not the reason.
   - Only if the answer names the trade-off, copy those exact words into `tradeoff_quote`.
   Rate what they said, not what they meant. Never rate up to be kind: a wrong `clear` hides the gap this exists to find.
5. Tell them the rating in a few words. For `partial` or `not_yet`, give the missing piece in one or two sentences.

## `<ticket-id>`: questions on one ticket

Any argument that is not `open`, `drill`, `why` or `history` is a ticket id. This is for right after coding a
ticket: the developer ships this code, so they should be able to explain it. Practice, not an exam. Be direct and kind.

1. Call `list_decisions` with the ticket id. If the ticket does not exist, say so and stop: do not open the report or
   do anything else. If it has no decisions, say so, suggest `/devgym:track <ticket-id>` while
   coding next time, then offer the `questions` from `grow_status` instead.
2. Pick 2 or 3 as in **Picking decisions**, and ask them as in **Asking about a decision**.
3. Wrap up with a short table: decision, rating. Add one line on what to look at again, if anything. Say the answers
   are saved on this machine only, and that `/devgym:grow` shows how they count.

### Picking decisions

Pick the decisions where understanding matters most. Prefer, in this order:

1. Decisions with `explain_back_count` of 0.
2. Origin `ai`: Claude chose it, so the developer may not know why.
3. Decisions that would be costly to get wrong: data, security, limits, error handling, structure.

Pick 3 when there are enough good ones, otherwise 2. With a single decision, ask about that one.
Never ask about a decision whose origin is `dev` only to fill the count: the developer made that choice themself.
Skip a decision that is already one of the `questions` from `grow_status`, so it is not asked twice.

### Asking about a decision

As in **Asking a question**, with these changes:

- Word the question from the decision's `summary`: say **what** was decided and **where** (file and function), and
  ask **why**. Do not give away the reason, and do not name any of the `alternatives` ("instead of showing an error"
  gives one away). Ask what else could have been done, or what would go wrong another way.
- Call `ask_question` with the session id, the `decision_id`, and the exact text. Pass `item_id` when the decision has
  no ladder item but one clearly fits (for example `BE.ERR.M2` for handling a failed outside call). If it is refused
  because no item fits, ask anyway, give feedback, and say this answer is not saved.

## `drill <item-id>`

1. Call `start_drill` with the item id and the session id. If it is refused, say why (the item must be Shown, or
   they must wait after a failed drill) and stop.
2. Ask the returned `prompt` exactly as it is. Say it is an interview-style question about a new situation.
3. Wait for the answer. It is saved by the hook.
4. Call `drill_key` with the drill's `question_id`. It returns the key points and red flags with their ids. It works
   only after the answer is saved, so you never see the key while asking.
5. Call `score_drill`. For each key point and red flag the answer really shows, give its id and the **exact words**
   from the answer. Do not stretch: a point the answer does not make is missed.
6. Show the result: passed or not; each key point as hit or missed, using the key's own wording; any red flag; then
   the study topics for the missed points.
7. Then call `grow_item` and say the item's real state. Do not guess it:
   - Shown in the work + passed drill → Proven.
   - Little chance in the work → two passed drills on different prompts plus one clear answer make it **Shown (by
     drill)**. If the item still needs that clear answer after a pass, ask **one** follow-up question: call
     `ask_question` with only `item_id` and the question text (why or how, about the drill topic), then rate it as
     usual. Shown by drill never becomes Proven until the skill shows in their work.

## `why <item-id>`

Call `grow_item`. Show the state and what it still needs. Then list, each with its id:

- code proofs and faults (file, function, ticket, date, who wrote it),
- answers (question, rating),
- drills (passed or not).

Say the developer can disagree with a piece of evidence or a drill score, and that disagreeing can only lower a
state, never raise it. If they want to, call `disagree` with the id and their reason in their own words.

## `history`

Call `grow_history`. Show each change as "item: from → to, date, reason", oldest first. Point out items that
moved up. If there are none yet, say so.

## Rules

- Never say a state or level the server did not return.
- No code, file contents or client names in anything you save.
- Do not judge the developer from this conversation. Use only what the tools return.
