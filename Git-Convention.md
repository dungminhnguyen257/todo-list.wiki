## Branch name convention
- Use hyphen separated names (e.g., branch-name)
- Use forward-slash separated branch groups/sub-groups (e.g., feat/main-page
- Use branch group keywords:
  - `feat`: feature branches
  - `bugfix`: development bug-fix branches
  - `hotfix`: production bug-fix branches
  - `wip`: work-in-progress branches
## Commit message convention
- Message header starts with a verb, uppercased first letter, uses present tense, summarizes what the changes are and/or why they are made. Max-character limit is 50.
- Message body is separated with the header by a blank line, should states clearly states what the changes are and/or why they are made. Max-character limit: 72   
See [Commit Message Guideline](https://gist.github.com/lisawolderiksen/a7b99d94c92c6671181611be1641c733#using-git-commit-message-templates-to-write-better-commit-messages)

## Git workflow
### Feature/Bugfix work
Steps to work on a feature/bugfix:
- branch off of base branch (main) to create a new branch. Remember to follow naming convention

  `git checkout -b <branch-name>` or `git switch -c <branch-name>`
- Make code changes
- When done, run the following:

  `git add <file1> <file2>` to manually stage files or `git add .` to stage all files in current directory
- Commit the changes

  `git commit -m "Add meaningful changes"`
- Push the commit(s)

  `git push origin HEAD` (first-time push of this branch) or `git push`
### How to resolve conflicts
Conflicts may occur after `git pull` is executed and the remote changes conflict with local changes. Steps to resolve conflicts:
- Open VSCode and go through files that have conflicts. For each conflict, choose one of the options `Accept Current Changes | Accept Incoming Changes | Accept Both Changes`
- After all conflicts have been resolved, save all the changes (Cmd + Option + S)
- Stage all the changes

  `git add .`
- At this point, all conflicts are marked resolved by git. We may continue working on code or commit the changes

  `git commit -m "Resolve conflicts with upstream"`