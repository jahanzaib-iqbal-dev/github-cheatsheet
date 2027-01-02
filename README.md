# GitHub & Git Cheatsheet

> A new Git/GitHub tip added every day for 365 days.
> Practical commands for React Native, Node.js, and web developers.

![Days](https://img.shields.io/badge/tips-235%20%2F%20365-blue)

## Tips So Far

<!-- TIPS_START -->
### Day 235 — GitHub Insights
`GitHub Features` · 2027-01-02

```bash
# Repo → Insights → Traffic
```

> See how many people are visiting and cloning your repository.

---
### Day 234 — Add a license
`GitHub Features` · 2027-01-01

```bash
gh api repos/owner/repo --field has_issues=true
```

> Always add a LICENSE file so people know how they can use your code.

---
### Day 233 — GitHub Sponsors
`GitHub Features` · 2026-12-31

```bash
# Profile → Sponsors → Get started
```

> Let people support your open source work financially.

---
### Day 232 — Auto-merge dependabot PRs
`GitHub Features` · 2026-12-30

```bash
# Settings → General → Auto-merge
```

> Automatically merge passing dependency update PRs.

---
### Day 231 — Dependabot security alerts
`GitHub Features` · 2026-12-29

```bash
# Repo → Settings → Security → Dependabot alerts
```

> Get automatic alerts when your dependencies have vulnerabilities.

---
### Day 230 — CODEOWNERS file
`GitHub Features` · 2026-12-28

```bash
# .github/CODEOWNERS\n# src/ @username
```

> Automatically request reviews from the right person per folder.

---
### Day 229 — PR template
`GitHub Features` · 2026-12-27

```bash
# .github/PULL_REQUEST_TEMPLATE.md
```

> Automatically pre-fill PR descriptions with a checklist.

---
### Day 228 — Issue templates
`GitHub Features` · 2026-12-26

```bash
# .github/ISSUE_TEMPLATE/bug_report.md
```

> Create templates so bug reports always include key information.

---
### Day 227 — GitHub Wiki
`GitHub Features` · 2026-12-25

```bash
# Repo → Wiki → Create first page
```

> Add detailed documentation to your repo using the built-in Wiki.

---
### Day 226 — GitHub Discussions
`GitHub Features` · 2026-12-24

```bash
# Repo → Settings → Features → Discussions
```

> Enable GitHub Discussions for community Q&A in your repo.

---
### Day 225 — Automate changelog
`Node.js + Git` · 2026-12-23

```bash
npx conventional-changelog -p angular -i CHANGELOG.md -s
```

> Generate a changelog from your Conventional Commits history.

---
### Day 224 — Use npm version to tag
`Node.js + Git` · 2026-12-22

```bash
npm version patch
```

> Automatically bump version and create a git tag.

---
### Day 223 — Ignore dist folder
`Node.js + Git` · 2026-12-21

```bash
echo 'dist/' >> .gitignore
```

> Never commit compiled build output to the repository.

---
### Day 222 — Enforce commit message format
`Node.js + Git` · 2026-12-20

```bash
npx husky add .husky/commit-msg "npx commitlint --edit"
```

> Reject commits that don't follow Conventional Commits format.

---
### Day 221 — Run pre-commit check
`Node.js + Git` · 2026-12-19

```bash
npx husky add .husky/pre-commit "npm test"
```

> Block commits if tests fail using a husky pre-commit hook.

---
### Day 220 — Find deleted file in history
`Tips & Tricks` · 2026-12-18

```bash
git log --all --full-history -- path/to/file.js
```

> Locate a file that was deleted and find its last commit.

---
### Day 219 — List commits touching a file
`Tips & Tricks` · 2026-12-17

```bash
git log --follow --oneline -- src/App.tsx
```

> See every commit that modified a specific file.

---
### Day 218 — See diff of specific file
`Tips & Tricks` · 2026-12-16

```bash
git diff main -- src/App.tsx
```

> Compare a single file between current branch and main.

---
### Day 217 — Move commit to correct branch
`Tips & Tricks` · 2026-12-16

```bash
git cherry-pick abc1234 && git reset --hard HEAD~1
```

> Move a commit made on wrong branch to the right one.

---
### Day 216 — Undo a git push
`Tips & Tricks` · 2026-12-15

```bash
git revert HEAD && git push
```

> Safest way to undo a pushed commit — creates a new revert commit.

---
### Day 215 — Git stats for a file
`Productivity` · 2026-12-14

```bash
git log --follow -p -- src/App.tsx
```

> See the full history and diffs for a specific file.

---
### Day 214 — Quickly switch branches with fzf
`Productivity` · 2026-12-13

```bash
git checkout $(git branch | fzf)
```

> Use fuzzy finder to interactively choose a branch to switch to.

---
### Day 213 — Use fzf with git log
`Productivity` · 2026-12-12

```bash
git log --oneline | fzf
```

> Fuzzy search through git history interactively.

---
### Day 212 — Save terminal state with tmux
`Productivity` · 2026-12-11

```bash
tmux new -s dev
```

> Keep your terminal sessions alive even when disconnected.

---
### Day 211 — Use git worktree for hotfixes
`Productivity` · 2026-12-09

```bash
git worktree add ../hotfix main
```

> Fix a bug on main while continuing feature work in another folder.

---
### Day 210 — Send notification on failure
`GitHub Actions` · 2026-12-08

```bash
if: failure()
```

> Add a step with if: failure() to run only when job fails.

---
### Day 209 — Upload build artifact
`GitHub Actions` · 2026-12-07

```bash
uses: actions/upload-artifact@v4
```

> Save build output to download or use in later jobs.

---
### Day 208 — Matrix builds
`GitHub Actions` · 2026-12-06

```bash
strategy:\n  matrix:\n    node: [18, 20, 22]
```

> Run same job across multiple Node.js versions in parallel.

---
### Day 207 — Run job only on main
`GitHub Actions` · 2026-12-05

```bash
if: github.ref == 'refs/heads/main'
```

> Conditional step that only runs when branch is main.

---
### Day 206 — Pass secrets to workflow
`GitHub Actions` · 2026-12-04

```bash
env:\n  TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

> Use GitHub secrets safely in workflow environment variables.

---
### Day 205 — Prune deleted remote branches
`Advanced Git` · 2026-12-03

```bash
git fetch --prune
```

> Remove local references to remote branches that no longer exist.

---
### Day 204 — Track remote branch
`Advanced Git` · 2026-12-02

```bash
git checkout --track origin/feature/login
```

> Create a local branch that tracks a remote branch.

---
### Day 203 — Show all remote branches
`Advanced Git` · 2026-11-30

```bash
git branch -r
```

> List all branches that exist on the remote.

---
### Day 202 — See merge base
`Advanced Git` · 2026-11-29

```bash
git merge-base main feature/login
```

> Find the common ancestor commit of two branches.

---
### Day 201 — Rebase onto another branch
`Advanced Git` · 2026-11-28

```bash
git rebase --onto main feature/old feature/new
```

> Move a range of commits from one base to another.

---
### Day 200 — Day 200 — Keep Going!
`Advanced Git` · 2026-11-27

```bash
git log --oneline | wc -l
```

> You are 200 days in. Count your commits and celebrate progress!

---
### Day 199 — See size of repo
`Advanced Git` · 2026-11-26

```bash
git count-objects -vH
```

> Check how much disk space your repo takes.

---
### Day 198 — List all tracked files
`Advanced Git` · 2026-11-25

```bash
git ls-files
```

> Show every file currently tracked by Git.

---
### Day 197 — Git grep — search in code
`Advanced Git` · 2026-11-24

```bash
git grep "useState" -- '*.tsx'
```

> Search for a string across all tracked files.

---
### Day 196 — Patch file from another branch
`Advanced Git` · 2026-11-23

```bash
git checkout feature/login -- src/auth.js
```

> Grab a single file from another branch without merging.

---
### Day 195 — Disable a workflow
`GitHub CLI` · 2026-11-22

```bash
gh workflow disable daily.yml
```

> Temporarily pause a workflow without deleting it.

---
### Day 194 — Enable GitHub Actions
`GitHub CLI` · 2026-11-21

```bash
gh workflow enable daily.yml
```

> Enable a disabled workflow from terminal.

---
### Day 193 — List repo collaborators
`GitHub CLI` · 2026-11-20

```bash
gh api repos/owner/repo/collaborators
```

> See who has access to a repository.

---
### Day 192 — Download workflow artifact
`GitHub CLI` · 2026-11-19

```bash
gh run download
```

> Download artifacts produced by a workflow run.

---
### Day 191 — Check PR status
`GitHub CLI` · 2026-11-18

```bash
gh pr checks 123
```

> See if all CI checks pass on a pull request.

---
### Day 190 — Request review on PR
`GitHub CLI` · 2026-11-17

```bash
gh pr edit 123 --add-reviewer username
```

> Assign a reviewer to your pull request.

---
### Day 189 — Create PR as draft
`GitHub CLI` · 2026-11-16

```bash
gh pr create --draft
```

> Open a draft PR that is not ready for review yet.

---
### Day 188 — Add label to issue
`GitHub CLI` · 2026-11-15

```bash
gh issue edit 42 --add-label "bug"
```

> Label issues directly from terminal.

---
### Day 187 — View PR diff
`GitHub CLI` · 2026-11-14

```bash
gh pr diff 123
```

> See the code changes in a PR directly in terminal.

---
### Day 186 — Set default repo
`GitHub CLI` · 2026-11-13

```bash
gh repo set-default owner/repo
```

> Set which repo gh commands target by default.

---
### Day 185 — Colorize git output
`Tips & Tricks` · 2026-11-12

```bash
git config --global color.ui auto
```

> Enable colored output for easier reading in terminal.

---
### Day 184 — Use git notes
`Tips & Tricks` · 2026-11-11

```bash
git notes add -m "Reviewed by team" abc1234
```

> Attach notes to commits without changing history.

---
### Day 183 — Auto correct typos
`Tips & Tricks` · 2026-11-10

```bash
git config --global help.autocorrect 1
```

> Git will auto-correct mistyped commands after 0.1 seconds.

---
### Day 182 — List files in a commit
`Tips & Tricks` · 2026-11-09

```bash
git diff-tree --no-commit-id -r --name-only abc1234
```

> See exactly which files a specific commit changed.

---
### Day 181 — Compare two branches
`Tips & Tricks` · 2026-11-08

```bash
git diff main..feature/login
```

> See all differences between two branches.

---
### Day 180 — Find commits by message
`Tips & Tricks` · 2026-11-07

```bash
git log --grep="login"
```

> Search commit history for a keyword in commit messages.

---
### Day 179 — See contributors
`Tips & Tricks` · 2026-11-06

```bash
git shortlog -sn
```

> List contributors sorted by number of commits.

---
### Day 178 — Clone specific branch
`Tips & Tricks` · 2026-11-05

```bash
git clone -b develop https://github.com/user/repo.git
```

> Clone and checkout a specific branch directly.

---
### Day 177 — Clone only latest snapshot
`Tips & Tricks` · 2026-11-04

```bash
git clone --depth 1 https://github.com/user/repo.git
```

> Shallow clone for faster downloads when you don't need history.

---
### Day 176 — Find large files in repo
`Tips & Tricks` · 2026-11-03

```bash
git rev-list --objects --all | sort -k 2 > allfileshas.txt
```

> Identify large files that are bloating your repository.

---
### Day 175 — Branch per platform fix
`React Native + Git` · 2026-11-02

```bash
git checkout -b fix/ios-keyboard-overlap
```

> Use platform-specific branch names when fixing platform bugs.

---
### Day 174 — Tag app releases
`React Native + Git` · 2026-11-01

```bash
git tag -a v1.0.0 -m "App Store release v1.0.0"
```

> Tag every app store submission for easy rollback reference.

---
### Day 173 — Ignore Expo .expo folder
`React Native + Git` · 2026-10-31

```bash
echo '.expo/' >> .gitignore
```

> The .expo folder contains local dev config, not needed in git.

---
### Day 172 — Ignore Android build artifacts
`React Native + Git` · 2026-10-30

```bash
echo 'android/build/' >> .gitignore
```

> Keep Android build output out of your repository.

---
### Day 171 — Ignore iOS build artifacts
`React Native + Git` · 2026-10-29

```bash
echo 'ios/build/' >> .gitignore
```

> Keep iOS build output out of your repository.

---
### Day 170 — Lint staged files only
`Node.js + Git` · 2026-10-28

```bash
npx lint-staged
```

> Only lint files that are staged, not the whole project.

---
### Day 169 — Git hook with husky
`Node.js + Git` · 2026-10-27

```bash
npx husky init
```

> Run linting or tests automatically before each commit.

---
### Day 168 — Use .nvmrc for Node version
`Node.js + Git` · 2026-10-26

```bash
echo '20' > .nvmrc && git add .nvmrc
```

> Commit .nvmrc so everyone uses the same Node version.

---
### Day 167 — Commit package-lock.json
`Node.js + Git` · 2026-10-25

```bash
git add package-lock.json
```

> Always commit the lock file to ensure consistent installs.

---
### Day 166 — Add node_modules to gitignore
`Node.js + Git` · 2026-10-24

```bash
echo 'node_modules/' >> .gitignore
```

> Never commit node_modules — install from package.json instead.

---
### Day 165 — Enable 2FA on GitHub
`Security` · 2026-10-23

```bash
# Settings → Password & Auth → Two-factor authentication
```

> Protect your GitHub account with two-factor authentication.

---
### Day 164 — Sign commits with GPG
`Security` · 2026-10-22

```bash
git config --global commit.gpgsign true
```

> Add a verified badge to your commits with GPG signing.

---
### Day 163 — Rotate exposed secret
`Security` · 2026-10-21

```bash
# Invalidate old key → Generate new → Update env
```

> If a secret is committed by mistake, rotate it immediately.

---
### Day 162 — Scan for secrets in history
`Security` · 2026-10-20

```bash
# Use tool: git-secrets or trufflehog
```

> Check if any secrets were accidentally committed in the past.

---
### Day 161 — Never commit secrets
`Security` · 2026-10-19

```bash
echo '.env' >> .gitignore
```

> Always add .env to gitignore before your first commit.

---
### Day 160 — Use GitHub Codespaces
`GitHub Features` · 2026-10-18

```bash
gh codespace create
```

> Launch a full cloud development environment for any repo.

---
### Day 159 — Add topics to repo
`GitHub Features` · 2026-10-17

```bash
# Repo → About → Topics
```

> Add searchable topics like react-native, nodejs to your repo.

---
### Day 158 — Protect main branch
`GitHub Features` · 2026-10-16

```bash
# Repo → Settings → Branches → Add rule
```

> Require PR reviews before merging to main.

---
### Day 157 — GitHub Pages
`GitHub Features` · 2026-10-15

```bash
# Repo → Settings → Pages → Deploy from branch
```

> Host a static website directly from a GitHub repository for free.

---
### Day 156 — Enable private contributions
`GitHub Features` · 2026-10-14

```bash
# Settings → Profile → Include private contributions
```

> Show private repo activity on your contribution graph.

---
### Day 155 — GitHub Gists
`GitHub Features` · 2026-10-13

```bash
gh gist create filename.js
```

> Share code snippets publicly or privately via Gists.

---
### Day 154 — Pin repos to profile
`GitHub Features` · 2026-10-12

```bash
# Profile → Customize profile → Pin repositories
```

> Show your best 6 repos pinned at the top of your profile.

---
### Day 153 — GitHub profile README
`GitHub Features` · 2026-10-11

```bash
# Create repo: username/username with README.md
```

> A special repo with your username shows a custom profile README.

---
### Day 152 — Watch a repo for updates
`GitHub Features` · 2026-10-10

```bash
# Go to repo → Watch → All Activity
```

> Get notifications for issues, PRs, and releases.

---
### Day 151 — Star a repo via CLI
`GitHub Features` · 2026-10-09

```bash
gh repo view owner/repo # then star in browser
```

> Star repos you find useful to bookmark them.

---
### Day 150 — Reference issue in commit
`Commit Messages` · 2026-10-08

```bash
git commit -m "fix: crash on startup\n\nCloses #42"
```

> Linking to an issue will auto-close it when merged to main.

---
### Day 149 — Add body to commit
`Commit Messages` · 2026-10-07

```bash
git commit -m "feat: add login" -m "Implements JWT auth with refresh tokens"
```

> Add more context in the commit body after the subject.

---
### Day 148 — Keep subject under 72 chars
`Commit Messages` · 2026-10-06

```bash
git commit -m "feat: short and clear message here"
```

> GitHub truncates messages longer than 72 characters.

---
### Day 147 — perf prefix
`Commit Messages` · 2026-10-05

```bash
git commit -m "perf: reduce bundle size by 30%"
```

> Use perf: for performance improvements.

---
### Day 146 — test prefix
`Commit Messages` · 2026-10-04

```bash
git commit -m "test: add unit tests for login service"
```

> Use test: for adding or updating tests.

---
### Day 145 — refactor prefix
`Commit Messages` · 2026-10-03

```bash
git commit -m "refactor: extract auth logic to hook"
```

> Use refactor: for code restructuring without behavior change.

---
### Day 144 — docs prefix
`Commit Messages` · 2026-10-02

```bash
git commit -m "docs: update README installation steps"
```

> Use docs: for documentation-only changes.

---
### Day 143 — chore prefix
`Commit Messages` · 2026-10-01

```bash
git commit -m "chore: update dependencies"
```

> Use chore: for maintenance tasks that don't change logic.

---
### Day 142 — fix prefix
`Commit Messages` · 2026-09-30

```bash
git commit -m "fix: resolve crash on logout"
```

> Use fix: for bug fixes.

---
### Day 141 — feat prefix
`Commit Messages` · 2026-09-29

```bash
git commit -m "feat: add user authentication"
```

> Use feat: for new features following Conventional Commits.

---
### Day 140 — Push current branch shortcut
`Productivity` · 2026-09-28

```bash
git push origin HEAD
```

> Push current branch without typing its full name.

---
### Day 139 — Show branch in terminal
`Productivity` · 2026-09-27

```bash
# Add to ~/.zshrc: parse_git_branch()
```

> Display current git branch in your terminal prompt.

---
### Day 138 — Pull with rebase by default
`Productivity` · 2026-09-26

```bash
git config --global pull.rebase true
```

> Always rebase instead of merge when pulling.

---
### Day 137 — Auto setup remote tracking
`Productivity` · 2026-09-25

```bash
git config --global push.autoSetupRemote true
```

> Automatically set upstream on first push of a new branch.

---
### Day 136 — Set VS Code as git editor
`Productivity` · 2026-09-24

```bash
git config --global core.editor "code --wait"
```

> Use VS Code for commit messages and resolving conflicts.

---
### Day 135 — Set default branch to main
`Productivity` · 2026-09-23

```bash
git config --global init.defaultBranch main
```

> New repos will use main instead of master.

---
### Day 134 — See git config
`Productivity` · 2026-09-22

```bash
git config --list
```

> View all your current Git configuration settings.

---
### Day 133 — Open repo in VS Code
`Productivity` · 2026-09-21

```bash
code .
```

> Open current directory in Visual Studio Code.

---
### Day 132 — List SSH keys in agent
`SSH` · 2026-09-20

```bash
ssh-add -l
```

> See which SSH keys are currently loaded.

---
### Day 131 — Use SSH instead of HTTPS
`SSH` · 2026-09-19

```bash
git remote set-url origin git@github.com:user/repo.git
```

> Switch remote URL to SSH for password-free push/pull.

---
### Day 130 — Test SSH connection
`SSH` · 2026-09-18

```bash
ssh -T git@github.com
```

> Verify your SSH key works with GitHub.

---
### Day 129 — Copy SSH key to clipboard
`SSH` · 2026-09-17

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

> Copy your public key to paste into GitHub settings.

---
### Day 128 — Generate SSH key
`SSH` · 2026-09-16

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

> Create a secure SSH key for GitHub authentication.

---
### Day 127 — Ignore a whole folder
`.gitignore` · 2026-09-15

```bash
echo 'build/' >> .gitignore
```

> Ignore entire build or dist directories.

---
### Day 126 — Ignore all .log files
`.gitignore` · 2026-09-14

```bash
echo '*.log' >> .gitignore
```

> Wildcard pattern to ignore all files with .log extension.

---
### Day 125 — Global gitignore
`.gitignore` · 2026-09-13

```bash
git config --global core.excludesfile ~/.gitignore_global
```

> Set a global gitignore that applies to all repos.

---
### Day 124 — Untrack already committed file
`.gitignore` · 2026-09-12

```bash
git rm --cached filename.js
```

> Stop tracking a file without deleting it locally.

---
### Day 123 — Ignore .env files
`.gitignore` · 2026-09-11

```bash
echo '.env' >> .gitignore
```

> Keep secrets out of your repository.

---
### Day 122 — Ignore node_modules
`.gitignore` · 2026-09-10

```bash
echo 'node_modules/' >> .gitignore
```

> Never commit node_modules — always ignore them.

---
### Day 121 — Create .gitignore
`.gitignore` · 2026-09-09

```bash
touch .gitignore
```

> Create the file that tells Git what to ignore.

---
### Day 120 — Show files changed in commit
`Advanced Git` · 2026-09-08

```bash
git show --stat abc1234
```

> See which files were changed in a specific commit.

---
### Day 119 — Count commits
`Advanced Git` · 2026-09-07

```bash
git rev-list --count HEAD
```

> See total number of commits in the repo.

---
### Day 118 — Archive a repo
`Advanced Git` · 2026-09-06

```bash
git archive --format=zip HEAD > project.zip
```

> Export current repo state as a zip file.

---
### Day 117 — Worktree — work on two branches
`Advanced Git` · 2026-09-05

```bash
git worktree add ../hotfix hotfix/urgent
```

> Check out a second branch in a separate folder simultaneously.

---
### Day 116 — Update submodules
`Advanced Git` · 2026-09-04

```bash
git submodule update --init --recursive
```

> Initialize and update all submodules.

---
### Day 115 — Submodule add
`Advanced Git` · 2026-09-03

```bash
git submodule add https://github.com/user/repo
```

> Include another git repo inside your repo.

---
### Day 114 — Partial stage changes
`Advanced Git` · 2026-09-02

```bash
git add -p
```

> Interactively choose which changes to stage, hunk by hunk.

---
### Day 113 — Find which commit broke something
`Advanced Git` · 2026-09-01

```bash
git log -S "broken function"
```

> Search for commits that added or removed a specific string.

---
### Day 112 — See who changed a line
`Advanced Git` · 2026-08-31

```bash
git blame filename.js
```

> Show which commit and author last changed each line.

---
### Day 111 — Recover lost commit
`Advanced Git` · 2026-08-30

```bash
git checkout abc1234
```

> Use reflog to find the hash and checkout to recover.

---
### Day 110 — View reflog
`Advanced Git` · 2026-08-29

```bash
git reflog
```

> See every action you have done — useful for recovering lost commits.

---
### Day 109 — Bisect to find a bug
`Advanced Git` · 2026-08-28

```bash
git bisect start && git bisect bad && git bisect good v1.0
```

> Binary search through commits to find when a bug was introduced.

---
### Day 108 — Cherry pick a commit
`Advanced Git` · 2026-08-27

```bash
git cherry-pick abc1234
```

> Apply a specific commit from another branch to current branch.

---
### Day 107 — View all aliases
`Aliases` · 2026-08-26

```bash
git config --global --list | grep alias
```

> See all aliases you have configured.

---
### Day 106 — Save stash alias
`Aliases` · 2026-08-25

```bash
git config --global alias.save "stash push -m"
```

> Type git save 'message' to stash with name.

---
### Day 105 — Undo alias
`Aliases` · 2026-08-24

```bash
git config --global alias.undo "reset --soft HEAD~1"
```

> Type git undo to uncommit last change.

---
### Day 104 — Pretty log alias
`Aliases` · 2026-08-23

```bash
git config --global alias.lg "log --oneline --graph --all"
```

> Type git lg for a visual commit graph.

---
### Day 103 — Branch alias
`Aliases` · 2026-08-22

```bash
git config --global alias.br branch
```

> Type git br to list branches.

---
### Day 102 — Checkout alias
`Aliases` · 2026-08-21

```bash
git config --global alias.co checkout
```

> Type git co instead of git checkout.

---
### Day 101 — Short status alias
`Aliases` · 2026-08-20

```bash
git config --global alias.st "status -s"
```

> Type git st instead of git status -s.

---
### Day 100 — Setup Node.js in action
`GitHub Actions` · 2026-08-19

```bash
uses: actions/setup-node@v4\n  with:\n    node-version: 20
```

> Install a specific Node.js version in your workflow.

---
### Day 99 — Checkout code in action
`GitHub Actions` · 2026-08-18

```bash
uses: actions/checkout@v4
```

> Essential first step — clone your repo inside the runner.

---
### Day 98 — Cache dependencies
`GitHub Actions` · 2026-08-17

```bash
uses: actions/cache@v3
```

> Speed up workflows by caching node_modules or other deps.

---
### Day 97 — Use environment secret
`GitHub Actions` · 2026-08-16

```bash
secrets.MY_API_KEY
```

> Access a secret stored in GitHub repo settings.

---
### Day 96 — Run on push to main
`GitHub Actions` · 2026-08-15

```bash
on:\n  push:\n    branches: [main]
```

> Trigger workflow whenever code is pushed to main.

---
### Day 95 — Schedule daily action
`GitHub Actions` · 2026-08-14

```bash
cron: '0 9 * * *'
```

> Run a workflow every day at 9 AM UTC using cron syntax.

---
### Day 94 — Rerun failed workflow
`GitHub Actions` · 2026-08-13

```bash
gh run rerun --failed
```

> Retry only the failed jobs in a workflow.

---
### Day 93 — View workflow run logs
`GitHub Actions` · 2026-08-12

```bash
gh run view --log
```

> Read the full log output of a workflow run.

---
### Day 92 — List workflows
`GitHub Actions` · 2026-08-11

```bash
gh workflow list
```

> See all workflows in the repository.

---
### Day 91 — Trigger workflow manually
`GitHub Actions` · 2026-08-10

```bash
gh workflow run daily.yml
```

> Manually start a workflow from terminal.

---
### Day 90 — Watch a workflow run
`GitHub CLI` · 2026-08-09

```bash
gh run watch
```

> Follow a running workflow in real time.

---
### Day 89 — View workflow runs
`GitHub CLI` · 2026-08-08

```bash
gh run list
```

> See recent GitHub Actions runs.

---
### Day 88 — Search code
`GitHub CLI` · 2026-08-07

```bash
gh search code "useAuth" --language typescript
```

> Search for code patterns across GitHub.

---
### Day 87 — Search repos
`GitHub CLI` · 2026-08-06

```bash
gh search repos "react native starter" --sort stars
```

> Find popular repos matching a topic.

---
### Day 86 — List releases
`GitHub CLI` · 2026-08-05

```bash
gh release list
```

> See all published releases.

---
### Day 85 — Create a release
`GitHub CLI` · 2026-08-04

```bash
gh release create v1.0.0 --title "v1.0.0" --notes "First release"
```

> Publish a new GitHub release.

---
### Day 84 — Assign issue to yourself
`GitHub CLI` · 2026-08-03

```bash
gh issue edit 42 --assignee @me
```

> Assign an issue to yourself quickly.

---
### Day 83 — Close an issue
`GitHub CLI` · 2026-08-02

```bash
gh issue close 42
```

> Close an issue from the terminal.

---
### Day 82 — View an issue
`GitHub CLI` · 2026-08-01

```bash
gh issue view 42
```

> Read a specific issue by number.

---
### Day 81 — List issues
`GitHub CLI` · 2026-07-31

```bash
gh issue list
```

> See all open issues in current repo.

---
### Day 80 — Create an issue
`GitHub CLI` · 2026-07-30

```bash
gh issue create --title "Bug: crash on login"
```

> Open a new GitHub issue from terminal.

---
### Day 79 — Close a PR
`GitHub CLI` · 2026-07-29

```bash
gh pr close 123
```

> Close a pull request without merging.

---
### Day 78 — Merge a PR
`GitHub CLI` · 2026-07-28

```bash
gh pr merge 123 --squash
```

> Merge a pull request using squash strategy.

---
### Day 77 — Checkout a PR
`GitHub CLI` · 2026-07-27

```bash
gh pr checkout 123
```

> Switch to the branch of a pull request locally.

---
### Day 76 — View a PR
`GitHub CLI` · 2026-07-26

```bash
gh pr view 123
```

> Read the details of a specific pull request.

---
### Day 75 — List open PRs
`GitHub CLI` · 2026-07-25

```bash
gh pr list
```

> See all open pull requests in current repo.

---
### Day 74 — Create a PR
`GitHub CLI` · 2026-07-24

```bash
gh pr create --title "feat: new feature" --fill
```

> Open a pull request from current branch.

---
### Day 73 — Fork a repo
`GitHub CLI` · 2026-07-23

```bash
gh repo fork owner/repo
```

> Fork a repository to your account.

---
### Day 72 — View repo in browser
`GitHub CLI` · 2026-07-22

```bash
gh repo view --web
```

> Open current repo in your default browser.

---
### Day 71 — List your repos
`GitHub CLI` · 2026-07-21

```bash
gh repo list
```

> See all your GitHub repositories.

---
### Day 70 — Clone a repo
`GitHub CLI` · 2026-07-20

```bash
gh repo clone owner/repo
```

> Clone any GitHub repository easily.

---
### Day 69 — Create a repo
`GitHub CLI` · 2026-07-19

```bash
gh repo create my-app --public
```

> Create a new GitHub repository from terminal.

---
### Day 68 — Check login status
`GitHub CLI` · 2026-07-18

```bash
gh auth status
```

> Verify you are logged in and see your username.

---
### Day 67 — Login to GitHub
`GitHub CLI` · 2026-07-17

```bash
gh auth login
```

> Authenticate with your GitHub account.

---
### Day 66 — Install GitHub CLI
`GitHub CLI` · 2026-07-16

```bash
brew install gh
```

> Install the official GitHub CLI on macOS.

---
### Day 65 — Delete a tag
`Tags` · 2026-07-15

```bash
git tag -d v1.0.0
```

> Remove a local tag.

---
### Day 64 — Push tags to remote
`Tags` · 2026-07-14

```bash
git push origin --tags
```

> Upload all local tags to remote.

---
### Day 63 — List all tags
`Tags` · 2026-07-13

```bash
git tag
```

> Show all tags in the repository.

---
### Day 62 — Create annotated tag
`Tags` · 2026-07-12

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
```

> Tag with a message — best practice for releases.

---
### Day 61 — Create a tag
`Tags` · 2026-07-11

```bash
git tag v1.0.0
```

> Mark a specific commit as a release version.

---
### Day 60 — Pull with rebase
`Remote` · 2026-07-10

```bash
git pull --rebase
```

> Pull and rebase instead of merge for cleaner history.

---
### Day 59 — Fetch without merging
`Remote` · 2026-07-09

```bash
git fetch origin
```

> Download remote changes without applying them.

---
### Day 58 — Change remote URL
`Remote` · 2026-07-08

```bash
git remote set-url origin https://github.com/user/new-repo.git
```

> Update the URL of an existing remote.

---
### Day 57 — Add a remote
`Remote` · 2026-07-07

```bash
git remote add origin https://github.com/user/repo.git
```

> Connect your local repo to a remote.

---
### Day 56 — View remote URLs
`Remote` · 2026-07-06

```bash
git remote -v
```

> See the fetch and push URLs for your remotes.

---
### Day 55 — Remove untracked files
`Undo` · 2026-07-05

```bash
git clean -fd
```

> Delete untracked files and directories.

---
### Day 54 — Discard all local changes
`Undo` · 2026-07-04

```bash
git checkout .
```

> Revert all unstaged changes in working directory.

---
### Day 53 — Add forgotten file to last commit
`Undo` · 2026-07-03

```bash
git add forgotten.js && git commit --amend --no-edit
```

> Add a file to the previous commit without changing message.

---
### Day 52 — Fix last commit message
`Undo` · 2026-07-02

```bash
git commit --amend -m "correct message"
```

> Change the message of your last commit before pushing.

---
### Day 51 — Revert a commit
`Undo` · 2026-07-01

```bash
git revert abc1234
```

> Create a new commit that undoes a specific commit safely.

---
### Day 50 — Undo and discard changes
`Undo` · 2026-06-30

```bash
git reset --hard HEAD~1
```

> Completely remove last commit and all changes. Dangerous!

---
### Day 49 — Undo last commit (unstage)
`Undo` · 2026-06-29

```bash
git reset HEAD~1
```

> Uncommit and unstage changes but keep files.

---
### Day 48 — Undo last commit (keep changes)
`Undo` · 2026-06-28

```bash
git reset --soft HEAD~1
```

> Uncommit but keep all your changes staged.

---
### Day 47 — Clear all stashes
`Stash` · 2026-06-27

```bash
git stash clear
```

> Delete all stashed entries at once.

---
### Day 46 — Drop a stash
`Stash` · 2026-06-26

```bash
git stash drop stash@{0}
```

> Delete a specific stash entry.

---
### Day 45 — Apply without removing
`Stash` · 2026-06-25

```bash
git stash apply
```

> Apply stash but keep it in the stash list.

---
### Day 44 — Apply latest stash
`Stash` · 2026-06-24

```bash
git stash pop
```

> Restore the latest stash and remove it from list.

---
### Day 43 — List stashes
`Stash` · 2026-06-23

```bash
git stash list
```

> See all saved stashes.

---
### Day 42 — Stash with a name
`Stash` · 2026-06-22

```bash
git stash push -m "wip: auth screen"
```

> Save stash with a descriptive label.

---
### Day 41 — Stash your work
`Stash` · 2026-06-21

```bash
git stash
```

> Temporarily save changes without committing.

---
### Day 40 — Squash commits
`Rebase` · 2026-06-20

```bash
git rebase -i HEAD~3 # change pick to squash
```

> Combine multiple commits into one clean commit.

---
### Day 39 — Interactive rebase
`Rebase` · 2026-06-19

```bash
git rebase -i HEAD~3
```

> Edit, squash, or reorder the last 3 commits.

---
### Day 38 — Continue after conflict
`Rebase` · 2026-06-18

```bash
git rebase --continue
```

> After fixing a conflict during rebase, continue the process.

---
### Day 37 — Abort a rebase
`Rebase` · 2026-06-17

```bash
git rebase --abort
```

> Cancel a rebase in progress and restore original state.

---
### Day 36 — Rebase onto main
`Rebase` · 2026-06-16

```bash
git rebase main
```

> Replay your branch commits on top of main.

---
### Day 35 — Mark conflict resolved
`Merging` · 2026-06-15

```bash
git add filename.js && git commit
```

> After fixing conflicts, stage and commit to complete merge.

---
### Day 34 — Check merge conflicts
`Merging` · 2026-06-14

```bash
git status
```

> After a conflict, git status shows which files need fixing.

---
### Day 33 — Abort a merge
`Merging` · 2026-06-13

```bash
git merge --abort
```

> Cancel an in-progress merge and go back to before.

---
### Day 32 — Merge with no fast-forward
`Merging` · 2026-06-12

```bash
git merge --no-ff feature/login
```

> Always create a merge commit for cleaner history.

---
### Day 31 — Merge a branch
`Merging` · 2026-06-11

```bash
git merge feature/login
```

> Merge another branch into your current branch.

---
### Day 30 — Push new branch to remote
`Branches` · 2026-06-10

```bash
git push -u origin feature/login
```

> Push and set upstream tracking for a new branch.

---
### Day 29 — Rename current branch
`Branches` · 2026-06-09

```bash
git branch -m new-name
```

> Rename the branch you are currently on.

---
### Day 28 — Delete remote branch
`Branches` · 2026-06-08

```bash
git push origin --delete feature/login
```

> Remove a branch from the remote repository.

---
### Day 27 — Force delete branch
`Branches` · 2026-06-07

```bash
git branch -D feature/login
```

> Delete a branch even if it has unmerged changes.

---
### Day 26 — Delete local branch
`Branches` · 2026-06-06

```bash
git branch -d feature/login
```

> Delete a branch that has been merged.

---
### Day 25 — List all branches
`Branches` · 2026-06-05

```bash
git branch -a
```

> Show local and remote branches.

---
### Day 24 — Modern create and switch
`Branches` · 2026-06-04

```bash
git switch -c feature/login
```

> Newer syntax to create and switch branches.

---
### Day 23 — Create and switch
`Branches` · 2026-06-03

```bash
git checkout -b feature/login
```

> Create a new branch and switch to it immediately.

---
### Day 22 — Switch to a branch
`Branches` · 2026-06-02

```bash
git checkout feature/login
```

> Switch your working directory to another branch.

---
### Day 21 — Create a branch
`Branches` · 2026-06-01

```bash
git branch feature/login
```

> Create a new branch without switching to it.

---
### Day 20 — Discard local changes
`Git Basics` · 2026-05-31

```bash
git restore filename.js
```

> Revert a file back to last committed state.

---
### Day 19 — Unstage a file
`Git Basics` · 2026-05-30

```bash
git restore --staged filename.js
```

> Remove a file from staging without losing changes.

---
### Day 18 — See staged changes
`Git Basics` · 2026-05-29

```bash
git diff --staged
```

> Show changes that are staged and ready to commit.

---
### Day 17 — See what changed
`Git Basics` · 2026-05-28

```bash
git diff
```

> Show unstaged changes in your working directory.

---
### Day 16 — See last 5 commits
`Git Basics` · 2026-05-25

```bash
git log --oneline -5
```

> Limit log output to the last 5 commits.

---
### Day 15 — Pretty log with graph
`Git Basics` · 2026-05-24

```bash
git log --oneline --graph --all
```

> Visualize branches and merges in the terminal.

---
### Day 14 — View commit history
`Git Basics` · 2026-05-23

```bash
git log --oneline
```

> See all commits in a compact one-line format.

---
### Day 13 — Pull latest changes
`Git Basics` · 2026-05-22

```bash
git pull
```

> Fetch and merge changes from the remote branch.

---
### Day 12 — Push to remote
`Git Basics` · 2026-05-21

```bash
git push origin main
```

> Upload your commits to the remote repository.

---
### Day 11 — Add and commit together
`Git Basics` · 2026-05-20

```bash
git commit -am "fix: typo in header"
```

> Stage tracked files and commit in one command.

---
### Day 10 — Commit with message
`Git Basics` · 2026-05-19

```bash
git commit -m "feat: add login screen"
```

> Save staged changes with a descriptive message.

---
### Day 9 — Stage one file
`Git Basics` · 2026-05-18

```bash
git add filename.js
```

> Stage a specific file only.

---
### Day 8 — Stage all changes
`Git Basics` · 2026-05-17

```bash
git add .
```

> Stage every changed file in current directory.

---
### Day 7 — Short status
`Git Basics` · 2026-05-16

```bash
git status -s
```

> Compact version of git status — M = modified, ? = untracked.

---
### Day 6 — Check status
`Git Basics` · 2026-05-15

```bash
git status
```

> See which files are staged, unstaged, or untracked.

---
### Day 5 — Clone a repo
`Git Basics` · 2026-05-14

```bash
git clone https://github.com/user/repo.git
```

> Download a remote repository to your machine.

---
### Day 4 — Initialize a repo
`Git Basics` · 2026-05-13

```bash
git init
```

> Start tracking a project with Git.

---
### Day 3 — Set your email
`Git Basics` · 2026-05-12

```bash
git config --global user.email "you@example.com"
```

> Set your email for all commits globally.

---
### Day 2 — Set your username
`Git Basics` · 2026-05-11

```bash
git config --global user.name "Your Name"
```

> Set your name for all commits globally.

---
### Day 1 — Check Git version
`Git Basics` · 2026-05-10

```bash
git --version
```

> Always know what version of Git you are running.

---
<!-- TIPS_END -->

---

*New tip added every day. Star the repo to follow along!*
