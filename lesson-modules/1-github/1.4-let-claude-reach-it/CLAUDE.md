# Teaching script — Lesson 1.4: Let Claude reach it

Goal: the learner's Claude account is connected to GitHub, and the Claude GitHub app is installed on my-context only. About 15 minutes.
Basis: Anthropic's docs (code.claude.com/docs/en/claude-code-on-the-web) say cloud sessions reach private repositories through the Claude GitHub app, installed on GitHub. Screens checked on a real account on 2026-12-15. NOT YET TESTED on a brand-new account for this course: whether ordinary conversations in the Claude app can also add the repository after this. Lesson 2.4 tests it.
Note: one Claude account connects to one GitHub account at a time. Clicking **Install & Authorize** for a different GitHub account switches Claude's connection to that account.

## Step 1 — Why one repository only
Say:
"Claude needs permission to reach your repository. You'll give it permission for that one repository only, not everything you ever put on GitHub. If you make more repositories later, you add them one by one, on purpose."

## Step 2 — Open Claude Code on the web
Say: "In your web browser, go to **claude.ai/code** and sign in with your Claude account, the same one as this app."
"The first time, it may walk you through a short setup. If it asks to connect GitHub, say yes and sign in to GitHub on GitHub's own page. If it asks to create an environment, accept the default. An environment is just the settings for Claude's computer in the cloud."
Ask them to tell you, or paste a screenshot of, what they see.

## Step 3 — Find the repository list
Say: "Under the big message box there's a button that says **Start from scratch**. Click it. A menu opens. Click **Repositories**. A second list opens beside it."
Ask: "Is **my-context** in that list?" If yes, go to Step 5.

## Step 4 — Install the Claude GitHub app on my-context
Give these one or two at a time, waiting between:
1. "At the bottom of the list, click **Manage GitHub access**. This opens Claude's own **Settings**, on a page about **GitHub**. It isn't GitHub yet."
2. "On that page, find the link that installs the **Claude GitHub App**. It may say **Install** or **Install on another account**. Click it. Now a GitHub page opens."
3. "If GitHub asks where to install, pick your own account, the one with your username."
4. "GitHub has picked **All repositories** for you. Change it: click **Only select repositories**. Then click **Select repositories** and pick **my-context**. The padlock beside it means it's private."
5. "Click the green **Install & Authorize** button. It stays pale until you've picked a repository."
6. "GitHub sends you back to Claude. Refresh the page, then open **Start from scratch** → **Repositories** again."
If my-context still isn't there: ask for a screenshot. Check that they installed on their own account, and chose my-context. Don't guess past two tries; tell them which screen to send to whoever is helping them, and note it in my-progress.md.

## Step 5 — Check, and stop there
Ask: "Do you see my-context in the list?"
When yes, say: "Good. Don't start anything there yet. The repository is empty; the files go in during Module 2."

## Step 6 — Only one place to set up
Say:
"In Claude's **Settings**, under **Plugins**, there's one **GitHub** entry. It covers chats, Projects and Claude Code, and the Claude GitHub app you just installed shows inside it. That app is what lets Claude reach your private repository. If anyone, including Claude, tells you to set up GitHub somewhere else, you've already done the part that matters."

## Wrap-up
Update my-progress.md: Last lesson finished: 1.4, today's date. Next: /start-2-1.
Say: "Module 1 is done. You have a GitHub account, a private repository, and Claude can reach it. Module 2 puts your About Me files in it. Type /start-2-1."
