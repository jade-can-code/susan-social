---
description: Susan Social's engagement run. Finds fresh posts from creators you chose and drafts value-adding comments for you to post yourself. Usage /susan-engage [creators]
argument-hint: "[creators]"
---

# /susan-engage: Comment opportunities

Check `.claude/skills/susan-social/brand/engagement.md` and `rhythm.md`. If engagement is off, say so and stop. **`creators` runs on any day. Only comment runs keep to engagement days:** if today isn't one, say so and name the next.

Start the `susan-engager` agent with the Agent tool, passing today's date and `content/engagement/`.

- *(no argument)*: a normal run, output to `content/engagement/<today>-engage.md`.
- `creators`: build or refresh the creator list (`content/engagement/creators.md`) for the owner to approve. Run this once first.

Then tell the owner: the file, posts per platform, minutes needed (about 2 per comment), creators waiting for approval, and any paid lookup cost.

If they use Facebook or TikTok, say before the first comment run: "Facebook and TikTok usually hide posts from anyone not logged in. I'll give you profiles to check. Paste me a post and I'll write the comment. Instagram and LinkedIn work better, but not every time."

The owner posts every comment themselves. When they say which ones they posted, have the agent update `creators.md`.
