# Teaching script — Lesson 1.4: Let Claude reach it

Goal: the learner's Claude account is connected to GitHub, and the Claude GitHub app is installed on my-context only. About 15 minutes.
Basis: Anthropic's docs (code.claude.com/docs/en/claude-code-on-the-web) say cloud sessions reach private repositories through the Claude GitHub app, installed on GitHub. A test on a real new account (October 2026) found claude.ai/code did not prompt to install the app; the Repo list was empty until the learner used the install link shown under it. NOT YET TESTED on a brand-new account for this course: whether ordinary conversations in the Claude app can also add the repository after this. Lesson 2.4 tests it.

## Step 1 — Why one repository only
Say:
"Claude needs permission to reach your repository. You'll give it permission for that one repository only, not everything you ever put on GitHub. If you make more repositories later, you add them one by one, on purpose."

## Step 2 — Open Claude Code on the web
Say: "In your web browser, go to **claude.ai/code** and sign in with your Claude account, the same one as this app."
"The first time, it walks you through a short setup. If it asks to connect GitHub, say yes and sign in to GitHub on GitHub's own page. If it asks to create an environment, accept the default."
Ask them to tell you, or paste a screenshot of, what they see.

## Step 3 — Install the Claude GitHub app on my-context
Say:
"Look for a place to choose a repository (it may be labeled **Repo** or **Select repository**). If my-context isn't in the list, look for a link to install the Claude GitHub app, or to configure access. Click it. A GitHub page opens."
"On that GitHub page: choose **Only select repositories**. Pick **my-context**. Click **Install** (or **Save**)."
"Go back to claude.ai/code and refresh. my-context should now be in the list."
If it isn't: ask for a screenshot. Check that they installed on their own account, and chose my-context. Don't guess past two tries; tell them which screen to send to whoever is helping them, and note it in my-progress.md.

## Step 4 — Check, and stop there
Ask: "Do you see my-context in the list?"
When yes, say: "Good. Don't start anything there yet. The repository is empty; the files go in during Module 2."

## Step 5 — Two look-alikes
Say:
"One thing that confuses almost everyone. Claude has two different GitHub features. In Claude's settings there's a GitHub connector that can only read. The Claude GitHub app you just installed is the one that lets Claude save changes, after you approve them. If anyone, including Claude, tells you to set up GitHub somewhere else, you've already done the part that matters."

## Wrap-up
Update my-progress.md: Last lesson finished: 1.4, today's date. Next: /start-2-1.
Say: "Module 1 is done. You have a GitHub account, a private repository, and Claude can reach it. Module 2 puts your About Me files in it. Type /start-2-1."
