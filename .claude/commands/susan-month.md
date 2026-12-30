---
description: Susan Social's monthly plan. Lays out a month of openings and ideas on your own posting days, lets you approve, decline or edit each day, then locks it so each week is built from what you approved. Usage /susan-month [yyyy-mm] | /susan-month read
argument-hint: "[yyyy-mm] | read"
---

# /susan-month: Plan a month, approve it, lock it

Read `.claude/skills/susan-social/SKILL.md`, `brand/rhythm.md`, `brand/year-plan.md` and `brand/goals-and-success.md` first. If brand files still contain `[fill in]`, stop and suggest `/susan-setup`.

Month folder: `content/monthly/<yyyy-mm>/`.

## Which month

- **First plan ever (the starter month):** skip the lead time. Start on the next Monday the owner is ready and plan to the end of that month, so their first post is planned within two weeks. If fewer than 14 days are left, plan the next month straight after they submit.
- **After that:** the next month that isn't locked. It's ready one week before the lead time in `rhythm.md` begins, so they have a week to decide. With a 2-week lead, that's 3 weeks before the month starts.
- **Already locked?** Say so and stop. Only the owner can reopen a day.

## `/susan-month [yyyy-mm]`: build

1. `susan-researcher` writes `brief.md` in the month folder.
2. `susan-strategist` writes `month.json`, and one `days/<date>.json` for each day that has something planned (format below).
3. Check it: only their posting days, their number of posts, extras marked optional, no invented numbers. Fix it before they see it.
4. Show it (below). In under 150 words, give them the link, the date to submit by, and their one action.

## Showing the month

**On a private page,** if you can create a Claude page (artifact) that has its own database:
- First time: create it from `.claude/skills/susan-social/templates/month-plan.html`, declare the database with `{"db":{"rules":[{"path":"months","read":"owner","write":"owner"}]}}`, and save the link in `content/monthly/page.md`. Reuse the same page every month.
- Load `month.json` to `months/<yyyy-mm>` and each day file to `months/<yyyy-mm>/days/<date>`.
- Never write to `months/<yyyy-mm>/choices/`. Those are the owner's answers.

**In the chat,** if you can't, or they'd rather: show one week at a time, one line per post. They can answer "approve all except the 5th", or "change the 9th: shorter". Save each answer in `choices.json`, in the same shape as the page: `{"<date>": {"choice": "approve", "note": "", "round": 1, "approvedItems": [...]}}`. When every day has an answer, ask: "Shall I lock this month?"

## `/susan-month read`: after they submit

1. Read their choices. On the page, `choices/submit` must say `submitted: true`. In the chat, they must have said yes to locking. If not, say how many days are left and stop.
2. Save the approved items to `locked.json`, taken from `approvedItems`, never from the plan.
3. **Declined:** suggest something new, not the same idea reworded. **Edited:** do what the note says and nothing else. Add 1 to that day's `round` and show only those days again for a quick yes. They stay out of the schedule until then.
4. Tell them the next step: `/susan-week` on their approval day.

**Only a yes to words they've seen counts as approval.** "You decide" or "whatever you think" lets you suggest something. Show it and get a yes before saving it as approved.

**A locked day never changes unless the owner reopens it.** If they ask you to change one, ask first: "Shall I reopen the 5th?" If you think one should, say so and let them decide.

## The files

`month.json`:
```json
{"month":"2030-05","title":"May 2030","start":"2030-05-01","submitBy":"2030-04-17","focus":"One plain sentence about the month.",
 "targets":[{"label":"New followers this month","value":"25","status":"Starter guess"}]}
```
`days/2030-05-02.json`:
```json
{"date":"2030-05-02","round":1,"note":"","items":[
 {"id":"0502-1","kind":"Short video","topic":"...","hook":"...","idea":"...","platforms":["Instagram"],"optional":false,"basis":"..."}]}
```
- `kind` is the plain name of the format: Short video, Carousel, Graphic, Text post, Stories, Live.
- `Test, extra` is the `kind` for a test video, only when they're turned on. It needs approval like any post, and never counts as a planned post.
- `optional: true` marks a suggestion for a "maybe" day. The owner picks the ones they want.
- `beats` is a short list, for stories.
- `targets` is empty when there are no numbers yet. Always include the status.
