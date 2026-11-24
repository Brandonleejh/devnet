[Back to main index](README.md)

# Git and GitHub workflows

**Source:** Lab 3.3.11, pp. 1–15

Git tracks snapshots locally; GitHub hosts remote repositories. Work in the required folder. The lab uses master; newer repositories may use main. Check before substituting.

## Task index

- [01 Configure identity](#01-configure-identity)
- [02 Initialize local repository](#02-initialize-local-repository)
- [03 Create stage and commit](#03-create-stage-and-commit)
- [04 Modify and commit again](#04-modify-and-commit-again)
- [05 View history and compare commits](#05-view-history-and-compare-commits)
- [06 Create branch and switch](#06-create-branch-and-switch)
- [07 Commit on feature branch](#07-commit-on-feature-branch)
- [08 Merge feature into main branch](#08-merge-feature-into-main-branch)
- [09 Reproduce a merge conflict](#09-reproduce-a-merge-conflict)
- [10 Resolve merge conflict](#10-resolve-merge-conflict)
- [11 Abort unfinished merge](#11-abort-unfinished-merge)
- [12 Unstage a tracked file](#12-unstage-a-tracked-file)
- [13 Discard unstaged change](#13-discard-unstaged-change)
- [14 Undo a committed change safely](#14-undo-a-committed-change-safely)
- [15 Create remote repository in GitHub](#15-create-remote-repository-in-github)
- [16 Connect local repository to remote](#16-connect-local-repository-to-remote)
- [17 Push first commit to GitHub](#17-push-first-commit-to-github)
- [18 Rename local branch to main](#18-rename-local-branch-to-main)
- [19 Push subsequent changes](#19-push-subsequent-changes)
- [20 Clone an existing repository](#20-clone-an-existing-repository)
- [21 Fetch and pull changes](#21-fetch-and-pull-changes)
- [22 Handle rejected push](#22-handle-rejected-push)
- [23 Fix authentication or remote errors](#23-fix-authentication-or-remote-errors)
- [24 Ignore local artifacts and secrets](#24-ignore-local-artifacts-and-secrets)
- [25 Show current working changes only](#25-show-current-working-changes-only)
- [26 Track rename and removal](#26-track-rename-and-removal)
- [27 Inspect file at old commit without changing it](#27-inspect-file-at-old-commit-without-changing-it)
- [28 Check remote branches](#28-check-remote-branches)
- [29 Push a new feature branch](#29-push-a-new-feature-branch)
- [30 Create GitHub pull request](#30-create-github-pull-request)
- [31 Generate a GitHub personal access token](#31-generate-a-github-personal-access-token)
- [32 Remove and recreate incorrect remote](#32-remove-and-recreate-incorrect-remote)
- [33 Copy lab file into new study team repository](#33-copy-lab-file-into-new-study-team-repository)

## 01 Configure identity

**LAB**

```bash
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR_EMAIL"
git config --list
```

**Steps / notes:** Commit identity is not GitHub login. Use --local instead of --global inside a repository for repository-only settings.

**Verify / expected:** git config user.name; git config user.email

## 02 Initialize local repository

**LAB**

```bash
mkdir -p ~/labs/devnet-src/git-intro
cd ~/labs/devnet-src/git-intro
git init
ls -a
git status
```

**Steps / notes:** Hidden .git stores repository history. Do not delete it.

**Verify / expected:** On branch master or main; no commits yet.

## 03 Create stage and commit

**LAB**

```bash
echo "Learning Git" > DEVASC.txt
git status
git add DEVASC.txt
git status
git commit -m "Initial commit"
git log --oneline
```

**Steps / notes:** Untracked -> staged -> committed. Stage again after editing. git add . stages all changes in current tree; inspect before using.

**Verify / expected:** git status shows clean working tree.

## 04 Modify and commit again

**LAB + EXTENDED**

```bash
echo "Second line" >> DEVASC.txt
git diff
git add DEVASC.txt
git diff --cached
git commit -m "Add second line"
```

**Steps / notes:** git diff unstaged; --cached staged; commit saves staged snapshot.

**Verify / expected:** git log --oneline

## 05 View history and compare commits

**LAB + EXTENDED**

```bash
git log
git log --oneline --graph --all
git diff HEAD~1 HEAD
git show HEAD
```

**Steps / notes:** Use q to exit pager. HEAD~1 requires previous commit. For specific IDs use git diff OLD_ID NEW_ID.

**Verify / expected:** Plus lines added; minus removed.

## 06 Create branch and switch

**LAB**

```bash
git branch feature
git checkout feature
git branch
```

**Steps / notes:** Branch needs at least one commit. * marks current branch. Shortcut git checkout -b feature2 creates and checks out a new branch.

**Verify / expected:** * feature

## 07 Commit on feature branch

**LAB**

```bash
echo "Feature work" >> DEVASC.txt
git add DEVASC.txt
git commit -m "Implement feature"
git log --oneline
```

**Steps / notes:** Run after checking out feature. Main branch remains at old commit.

**Verify / expected:** git branch; git status

## 08 Merge feature into main branch

**LAB**

```bash
git checkout master
git merge feature
cat DEVASC.txt
git branch -d feature
```

**Steps / notes:** Use main instead of master if that is your base. Merge into CURRENT branch. -d refuses unmerged branch.

**Verify / expected:** Feature line present; branch deleted.

## 09 Reproduce a merge conflict

**LAB + EXTENDED**

```bash
git checkout master
echo "Original" > conflict.txt
git add conflict.txt
git commit -m "Base conflict example"
git checkout -b test
echo "Test branch" > conflict.txt
git add conflict.txt
git commit -m "Test edit"
git checkout master
echo "Master branch" > conflict.txt
git add conflict.txt
git commit -m "Master edit"
git merge test
```

**Steps / notes:** Practice in disposable repository with master branch. Both branches change same line, so merge may conflict.

**Verify / expected:** git status shows unmerged paths.

## 10 Resolve merge conflict

**LAB**

```bash
git status
cat conflict.txt
# Edit conflict.txt in VS Code or vi; remove markers and keep desired text
git add conflict.txt
git commit -m "Resolve merge conflict"
git log --oneline --graph --all
```

**Steps / notes:** Markers: <<<<<<< HEAD, =======, >>>>>>> test. Choose correct content (both if required); save before staging. VS Code offers Accept Current/Incoming/Both; review result.

**Verify / expected:** git status clean; file contains no conflict markers.

## 11 Abort unfinished merge

**EXTENDED**

```bash
git merge --abort
git status
```

**Steps / notes:** Only while merge in progress and when asked to abandon merge. Preserve unrelated changes first.

**Verify / expected:** No unmerged paths.

## 12 Unstage a tracked file

**EXTENDED**

```bash
git restore --staged DEVASC.txt
git status
```

**Steps / notes:** Keeps working file changes. For older Git use git reset HEAD DEVASC.txt; for initial untracked staged file use git rm --cached DEVASC.txt.

**Verify / expected:** Changes not staged.

## 13 Discard unstaged change

**EXTENDED**

```bash
git diff -- DEVASC.txt
# Only if you intend to lose unstaged edits:
git restore DEVASC.txt
```

**Steps / notes:** WARNING: restores file from index, losing unstaged changes. Older Git: git checkout -- DEVASC.txt.

**Verify / expected:** git diff -- DEVASC.txt empty.

## 14 Undo a committed change safely

**EXTENDED**

```bash
git revert HEAD
```

**Steps / notes:** Creates new inverse commit; use on shared history rather than force push. May need conflict resolution.

**Verify / expected:** git log --oneline

## 15 Create remote repository in GitHub

**LAB**

**Steps / notes:** Sign in > New repository > name (lab example devasc-study-team) > select visibility as instructed. For pushing existing local history, create empty repo without README/license/gitignore. Copy HTTPS URL.

**Verify / expected:** Repository page displays setup commands.

## 16 Connect local repository to remote

**LAB**

```bash
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git remote -v
```

**Steps / notes:** origin is an alias. Replace URL. If origin exists, inspect and use git remote set-url origin URL if correction is intended.

**Verify / expected:** Fetch and push URL match.

## 17 Push first commit to GitHub

**LAB + EXTENDED**

```bash
git branch
git push -u origin master
```

**Steps / notes:** Use actual local branch main/master. If HTTPS asks password, use authorized personal access token rather than account password. -u tracks upstream. Never include token in URL.

**Verify / expected:** Refresh GitHub repository and verify branch, files, commit.

## 18 Rename local branch to main

**EXTENDED**

```bash
git branch -M main
git push -u origin main
```

**Steps / notes:** Only when task calls for main; -M forces rename. Check current branch first.

**Verify / expected:** git branch; git remote -v

## 19 Push subsequent changes

**LAB + EXTENDED**

```bash
git status
git add DEVASC.txt
git commit -m "Update notes"
git push
```

**Steps / notes:** Requires upstream configured. Otherwise git push -u origin BRANCH.

**Verify / expected:** GitHub latest commit appears.

## 20 Clone an existing repository

**EXTENDED**

```bash
cd ~/labs/devnet-src
git clone https://github.com/YOUR_USER/YOUR_REPO.git
cd YOUR_REPO
git status
git remote -v
```

**Steps / notes:** Clone creates local directory and remote connection. Do not git init again.

**Verify / expected:** Files match remote.

## 21 Fetch and pull changes

**EXTENDED**

```bash
git fetch origin
git status
git pull --ff-only
```

**Steps / notes:** fetch updates remote tracking refs; pull integrates. --ff-only refuses divergent history. Save or commit work first.

**Verify / expected:** Branch up to date.

## 22 Handle rejected push

**EXTENDED**

```bash
git status
git fetch origin
git log --oneline --graph --all
# If appropriate and clean, integrate remote branch:
git merge origin/main
git push
```

**Steps / notes:** Use actual branch. Resolve conflicts if needed. If histories unrelated because both independently initialized, do not blindly force; clone remote and copy your files or follow instructor instructions.

**Verify / expected:** Push succeeds after integration.

## 23 Fix authentication or remote errors

**EXTENDED**

```bash
git remote -v
git branch
git status
```

**Steps / notes:** Authentication failed: verify account, token expiration, repository access, token scope. Repo not found may mean wrong URL or private repo access. src refspec does not match any often means no commit or wrong branch.

**Verify / expected:** Check remote and retry intended push.

## 24 Ignore local artifacts and secrets

**EXTENDED**

```bash
printf "__pycache__/\n.venv/\ndevfun/\ndevnew/\n.env\n" >> .gitignore
git add .gitignore
git commit -m "Ignore local artifacts"
```

**Steps / notes:** If a secret is already tracked, removing it from current tree does not remove history; revoke/rotate it immediately. Use git rm --cached FILE only when appropriate.

**Verify / expected:** git status --short

## 25 Show current working changes only

**EXTENDED**

```bash
git status --short
git diff --stat
git diff -- DEVASC.txt
```

**Steps / notes:** Short status two columns show index/worktree state; ?? untracked.

**Verify / expected:** Changed files summarized.

## 26 Track rename and removal

**EXTENDED**

```bash
git mv DEVASC.txt notes.txt
git status
git commit -m "Rename notes"
# To remove tracked file only if requested:
# git rm notes.txt
```

**Steps / notes:** git mv stages rename; git rm stages deletion.

**Verify / expected:** History and status show change.

## 27 Inspect file at old commit without changing it

**EXTENDED**

```bash
git log --oneline
git show HEAD~1:DEVASC.txt
```

**Steps / notes:** Needs previous commit and path at that commit. Avoid checkout old commit if just inspecting.

**Verify / expected:** Older file content.

## 28 Check remote branches

**EXTENDED**

```bash
git fetch origin
git branch -a
git branch -vv
```

**Steps / notes:** -a all local and remote tracking refs; -vv shows upstream.

**Verify / expected:** origin/main or origin/master.

## 29 Push a new feature branch

**EXTENDED**

```bash
git checkout -b feature2
# Edit and commit changes before pushing
git push -u origin feature2
```

**Steps / notes:** GitHub repository can host multiple branches. Merge via local Git or PR if instructed.

**Verify / expected:** Feature branch visible remotely.

## 30 Create GitHub pull request

**EXTENDED**

**Steps / notes:** Push feature branch. In GitHub open repo > Pull requests > New pull request; select base main/master and compare feature; review diff; create PR; merge only if task authorizes. This is not required by original lab.

**Verify / expected:** PR shows correct base and compare branch.

## 31 Generate a GitHub personal access token

**LAB + EXTENDED**

**Steps / notes:** The lab (p. 15) directs you to https://github.com/settings/tokens. Sign in, choose token creation, set a name and expiration, select only the needed repository permissions. Lab uses classic token with repo scope; for a fine-grained token, select your intended repository and Contents read/write as appropriate. Copy once to a secure location. During HTTPS push enter GitHub username and token when asked for password. UI may differ from lab; follow instructor settings. Never commit token or paste into remote URL.

**Verify / expected:** Authorized push succeeds. Revoke unused token after test.

## 32 Remove and recreate incorrect remote

**LAB**

```bash
git remote -v
git remote rm origin
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git remote -v
```

**Steps / notes:** Use only if origin is wrong. Alternative git remote set-url origin URL retains alias. Removing remote does not delete GitHub repo.

**Verify / expected:** Correct fetch and push URL.

## 33 Copy lab file into new study team repository

**LAB**

```bash
cd ~/labs/devnet-src/git-intro
mkdir -p devasc-study-team
cp DEVASC.txt devasc-study-team/
cd devasc-study-team
git init
git add DEVASC.txt
git commit -m "Add DEVASC.txt file to devasc-study-team"
```

**Steps / notes:** Lab Part 7 creates a separate local repo nested in git-intro. Work in child after git init; do not accidentally commit nested repo to parent. Then configure origin and push using prior use cases.

**Verify / expected:** git rev-parse --show-toplevel; git status
