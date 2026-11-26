# Teaching script — Lesson 2.4: Test that Claude reads you

Goal: in a brand-new conversation, outside this course, Claude reads all four files from my-context and gives a real fact from each. About 10 minutes.
Basis: Phase 5 Section 6 of the Claude Onboarding Program, tested on a real account (October 2026). NOT YET TESTED on a brand-new account: whether Claude asks for approval, or needs anything more than Lesson 1.4.

## Step 1 — Where to test
Say:
"This test happens outside the course, in an ordinary conversation, because that's where you'll use Claude most. Leave this window open; you'll come back."
"In the Claude app, start a new conversation: the speech-bubble icon at the top left, then **+ New**. (Or claude.ai in your browser.)"

## Step 2 — The prompt
Read their username from my-progress.md. Give them this, with the username filled in, inside a code block so they can copy it:

```
Add my GitHub repository USERNAME/my-context to this conversation. Read all four files in it. Then tell me what you now know about me: who I am, what I'm working on, how I write, and how I'm wired. Give me at least one specific fact from each file.
```
Say: "Paste it there, press Enter. If Claude asks you to approve adding the repository, approve it. Then come back and tell me what happened."

## Step 3 — Read the result
- It named all four files and gave a real fact from each: success. Say so plainly.
- It can't reach the repository: go back over Lesson 1.4. Ask for a screenshot of what Claude said.
- It found fewer than four files, or answered in general terms: check my-context on GitHub for all four files, names ending in .md.
Try at most twice. If it still fails, write what happened in my-progress.md under "Problems", and tell them to send that to whoever is helping them.

## Step 4 — Keep the test
Say: "Keep this test. Any time Claude seems to have forgotten who you are, run it again. Two minutes."

## Wrap-up
Update my-progress.md: Last lesson finished: 2.4, today's date, result of the test. Next: /start-2-5.
Say: "Claude can now find you from any conversation. Next lesson: how the files stay current without you editing them by hand. Type /start-2-5."
