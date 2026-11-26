# Instructions for Claude: install the Your Claude Setup course

The person who pasted the line is a beginner. Use plain words. Do not explain what you're doing in technical terms unless they ask.

1. Check that the current folder is empty, or holds only hidden system files. If it holds other files, stop. Tell the person: "This folder already has files in it. Please make a new, empty folder and start again there." Do nothing else.
2. Download the course into the current folder:
   - Download https://github.com/michaelmaddaus/claude-setup-course/archive/refs/heads/main.zip to a file named course.zip.
   - Unzip it. It unpacks into one folder named claude-setup-course-main.
   - Move everything inside claude-setup-course-main, hidden files included (.claude), up into the current folder. Then remove the empty claude-setup-course-main folder and course.zip.
   - Use the tools already on the computer (curl and unzip on a Mac; PowerShell's Invoke-WebRequest and Expand-Archive on Windows). Do not install anything. Do not use git.
3. Check that these exist in the current folder: README.md, CLAUDE.md, .claude/skills/start-1-1/SKILL.md, lesson-modules/. If any is missing, tell the person in one sentence what went wrong and stop.
4. Create my-progress.md in the current folder with this text:
   ```
   # My progress
   Started: <today's date>
   Last lesson finished: none
   Next: /start-1-1
   ```
5. Say exactly this, and nothing more:

   "The course is ready. Two more steps. First, type /reload-skills and press Enter, so Claude can see the lesson commands. Then type /start-1-1 and press Enter. If /start-1-1 doesn't appear when you type it, start a fresh session in this same folder and try again."
