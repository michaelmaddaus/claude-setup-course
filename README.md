# Your Claude Setup

A free, beginner course that runs inside Claude. You type a short command, and Claude teaches you one lesson, one step at a time.

When you finish, you have four things:
1. A GitHub account and one private place on it, called **my-context**.
2. Your About Me files in that place. Claude can read them from any conversation, on any computer.
3. Your **Instructions for Claude** filled in: a short note Claude reads before every conversation.
4. A Google Drive folder for your reference files, connected to Claude.

No coding. No terminal. About 2 to 3 hours in all, in sittings of 20 to 30 minutes.

## How to start

1. Install the Claude desktop app and sign in. (Lesson 0.1 below shows how.)
2. Make a new, empty folder named `claude-setup`, wherever you keep your files.
   - **Mac:** open Finder, go to the place you want it, then **File** → **New Folder**. Type `claude-setup` and press Enter.
   - **Windows:** open File Explorer, go to the place you want it, right-click an empty space, choose **New** → **Folder**. Type `claude-setup` and press Enter.
3. Open the Claude app and click the **Code** tab in the sidebar.
4. In the row under the box where you type, click the folder button and choose **Open folder…**. Pick the `claude-setup` folder you just made. (If it asks you to choose an environment first, pick the **Local** one.)
5. Paste this line into the box and press Enter:

   ```
   Fetch https://raw.githubusercontent.com/michaelmaddaus/claude-setup-course/main/INSTALL.md and follow it to start the course.
   ```

6. When Claude says it's done, type `/reload-skills` and press Enter. Then type `/start-1-1`.

## The lessons

| Module | Lesson | Command |
|---|---|---|
| 0 Getting Started | 0.1 Install the app | read [the page](lesson-modules/0-getting-started/0.1-install-the-app.md) |
| | 0.2 Get the course | the steps above |
| 1 GitHub | 1.1 Why the cloud, and what GitHub is | `/start-1-1` |
| | 1.2 Make your GitHub account | `/start-1-2` |
| | 1.3 Make your private repository | `/start-1-3` |
| | 1.4 Let Claude reach it | `/start-1-4` |
| 2 About Me files | 2.1 What the four files do | `/start-2-1` |
| | 2.2 Get your files ready (or an interview, about 45 to 60 minutes) | `/start-2-2` |
| | 2.3 Put them in | `/start-2-3` |
| | 2.4 Test that Claude reads you | `/start-2-4` |
| | 2.5 Changing them safely | `/start-2-5` |
| 3 Instructions for Claude | 3.1 Write them | `/start-3-1` |
| | 3.2 Test them | `/start-3-2` |
| 4 Google Drive | 4.1 Why Drive | `/start-4-1` |
| | 4.2 Build your References folder | `/start-4-2` |
| | 4.3 Connect Drive and test it | `/start-4-3` |
| 5 Where things live | 5.1 One home for each kind of file | `/start-5-1` |
| | 5.2 Graduation | `/start-5-2` |

Stopped partway? Type `/resume`.

Every lesson also has a plain page you can read without Claude, called REFERENCE_GUIDE.md, in its folder under `lesson-modules/`.

## Privacy

This course is public. Nothing you write goes back to it. Your files stay in your folder, your GitHub account and your Drive. Claude will never ask you for a password or a sign-in code. If it seems to, stop and type them yourself into the website, never into the chat.
