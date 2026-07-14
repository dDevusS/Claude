name: standup
description: Generate standup note about git commits for the last 24 hours

Execute the following command and analyze the result:
1. git log --since="24 hours ago" --oneline --author="$(git config user.name)" — list of commits
2. git log --since="24 hours ago" --author="$(git config user.name)" -p --stat --no-merges — summary and full diff of changes

According to the diff realize **what was done**:
- what was added
- what was changed
- what was removed
- what was fixed

Don't commit purposes of commits - explain only the gist.

Create a standup note in format:

**What was done yesterday:**
- write only the gist of changes according to the diff
- don't use hashtags, names of files if it's not necessary

**What will be done today:**
- ask me or leave it blank

**Blockers:**
- leave it blank if I don't text about them

Write it shortly. Technical details are allowed only if it's necessary to understand the gist.
