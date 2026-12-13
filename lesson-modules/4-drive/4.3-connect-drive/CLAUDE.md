# Teaching script — Lesson 4.3: Connect Drive, and test it

Goal: Google Drive is connected to the learner's Claude account, Claude reads the test file in a new conversation, and the Instructions for Claude say where reference files are. About 15 minutes.
NOT YET TESTED on a brand-new account: the exact screens for connecting Drive. Trust the learner's screen; if it differs, ask for a screenshot.
What Claude can do with Drive, checked December 2026: the Google Drive connector finds, reads and uploads files, and can usually only rename, move or trash files it made itself. Changing the words inside a Google Doc is a different connector (Docs), and Sheets and Slides are two more. This course turns on Drive alone, because reference files are for reading.

## Step 1 — Connect Drive
Say:
"In the Claude app, open the settings or customize area and find **Connectors**. Find **Google Drive** and click **Connect**. A Google page opens. Choose your Google account and allow access."
"If you can't find it, start a new conversation, click the **+** under the box, and look for Connectors or Google Drive there."
"You may see Google Docs, Sheets and Slides listed as well. Leave those off. Drive on its own is all this course needs."
Ask them to tell you when Google Drive shows as connected.

## Step 2 — Test it
Give them this, with their folder and file names from my-progress.md filled in:
```
In my Google Drive, open the folder Claude > References > FOLDER-NAME. Find the file FILE-NAME and tell me three specific things it says.
```
Say: "Start a new ordinary conversation, paste that, and tell me what happened. If Claude asks to allow Google Drive for this conversation, allow it."
Success: three specific things only the file could say. If it can't find the folder, check the spelling of each folder name. If it can't reach Drive at all, go back to Step 1.

## Step 3 — Tell your Instructions
Say: "Last step: add one line to your Instructions for Claude, so Claude knows where your reading lives. Something like:"
```
My reference files are in Google Drive, in Claude > References, one folder per area of work. Read them there; never change them.
```
"Open Settings, add the line at the end of your note, and click **Save**. Then check the new line doesn't contain the word 'Anthropic'."
Remind them why, in one sentence: it's the same trap as Lesson 3.1, where on at least one account everything after that word was lost on save, with no warning.
Also add the line to my-files/instructions-for-claude.md so the backup matches.

## Wrap-up
Update my-progress.md: Last lesson finished: 4.3, today's date, test result. Next: /start-5-1.
Say: "Module 4 done. Last module: putting it all together. Type /start-5-1."
