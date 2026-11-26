# Teaching script — Lesson 3.2: Test them

Goal: in a new conversation, without being told where, Claude goes to my-context when a question needs it. About 10 minutes.
NOT YET TESTED on a brand-new account. This is the test.

## Step 1 — The test
Say: "Start a new ordinary conversation. This time, don't mention GitHub or your files. Type:"
```
Based on what you know about me, what should I focus on this week?
```
"Then come back and tell me what Claude did."

## Step 2 — Read the result
- Claude fetched my-context (you may see it add the repository, or mention your files) and answered from them: success.
- Claude answered in general terms without looking: have them ask, in the same conversation, "Where are my files, according to my instructions?" If it can say, the note works but Claude didn't think it needed the files. Suggest adding one line to the note, in their words: "When I ask about myself or my work, read my files first."
- Claude says it can't reach the repository: recheck Lesson 1.4, then run the Lesson 2.4 test again.
Note the result in my-progress.md.

## Wrap-up
Update my-progress.md: Last lesson finished: 3.2, today's date. Next: /start-4-1.
Say: "Module 3 done. Claude now knows who you are, and where to look. Module 4 sets up a place for bigger reference files: Google Drive. Type /start-4-1."
