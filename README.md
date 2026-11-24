# ET0734 DevOps for Networking — Lab Test Reference

Week 6 (23–28 November 2026) • 50 minutes • Individual open book • 15%

## Start here

Use the task index in each chapter. Ctrl+F for commands or question wording. Each use case is independent unless stated. Replace placeholders (FILE, YOUR_USER, VM_IP, etc.) and follow the actual task. Do not paste entire chapters into a terminal.

**LAB** = derived from supplied lab; **SAMPLE TEST** = explicit sample requirement; **EXTENDED** = additional command or variant; **PRACTICE** = inferred exercise, not a predicted exam question. Code is adapted rather than a verbatim reproduction.

## Chapters

- [Emergency quick reference](00-QUICK-REFERENCE.md) — 7 use cases
- [Virtual lab environment](01-VIRTUAL-LAB.md) — 8 use cases
- [Linux command workflows](02-LINUX.md) — 65 use cases
- [Python programming essentials](03-PYTHON-BASICS.md) — 37 use cases
- [Python development tools](04-PYTHON-TOOLS.md) — 12 use cases
- [Git and GitHub workflows](05-GIT-GITHUB.md) — 33 use cases
- [Python classes and objects](06-PYTHON-CLASSES.md) — 11 use cases
- [Parse JSON, YAML and XML](07-DATA-PARSING.md) — 25 use cases
- [REST API simulator, curl and Postman](08-REST-API-POSTMAN.md) — 31 use cases
- [Integrate REST APIs with Python](09-REST-API-PYTHON.md) — 18 use cases
- [Sample lab test walkthrough](10-SAMPLE-LAB-SOLUTIONS.md) — 14 use cases
- [Troubleshooting and lookup](11-TROUBLESHOOTING.md) — 19 use cases

## Pre-test checklist

- VM starts and terminal, VS Code, Chromium, Postman work.
- GitHub login and repository permissions verified.
- Reference repository accessible; keep an offline copy.
- Confirm course rules allow GitHub reference access. Use private repository for course-related notes; do not upload original closed course PDFs or credentials.
- Test Python imports and simulator access.

## Upload to GitHub

Create a private repository on GitHub, select Add file > Upload files, upload the extracted Markdown files (not the ZIP), commit. Alternatively clone your repo, copy the Markdown files into it, then `git add .`, `git commit -m "Add lab reference"`, `git push`. Review staged files before committing.

The original sample lists Webex Teams as an extra but no corresponding lab is provided; it is outside the announced nine topics. Live services and VM networking must be verified in your own environment.

## A–Z command index

- `apt-get` → [Manage apt packages](02-LINUX.md#48-manage-apt-packages)
- `awk` → [Extract a field with awk and cut](02-LINUX.md#30-extract-a-field-with-awk-and-cut)
- `cat` → [Create a text file and append](02-LINUX.md#06-create-a-text-file-and-append)
- `cd` → [Find lab folders](01-VIRTUAL-LAB.md#02-find-lab-folders)
- `chmod` → [Allow only owner read and write](02-LINUX.md#14-allow-only-owner-read-and-write)
- `chown` → [Change owner or group](02-LINUX.md#18-change-owner-or-group)
- `cp` → [Copy and move files](02-LINUX.md#08-copy-and-move-files)
- `curl` → [Check installed tools](01-VIRTUAL-LAB.md#04-check-installed-tools)
- `cut` → [Extract a field with awk and cut](02-LINUX.md#30-extract-a-field-with-awk-and-cut)
- `date` → [Date and shutdown](02-LINUX.md#50-date-and-shutdown)
- `df` → [Check disks and memory](02-LINUX.md#41-check-disks-and-memory)
- `echo` → [Create a text file and append](02-LINUX.md#06-create-a-text-file-and-append)
- `find` → [Find files and use wildcards](02-LINUX.md#24-find-files-and-use-wildcards)
- `git add` → [Create stage and commit](05-GIT-GITHUB.md#03-create-stage-and-commit)
- `git branch` → [Create branch and switch](05-GIT-GITHUB.md#06-create-branch-and-switch)
- `git checkout` → [Create branch and switch](05-GIT-GITHUB.md#06-create-branch-and-switch)
- `git clone` → [Clone an existing repository](05-GIT-GITHUB.md#20-clone-an-existing-repository)
- `git commit` → [Create stage and commit](05-GIT-GITHUB.md#03-create-stage-and-commit)
- `git diff` → [Modify and commit again](05-GIT-GITHUB.md#04-modify-and-commit-again)
- `git fetch` → [Fetch and pull changes](05-GIT-GITHUB.md#21-fetch-and-pull-changes)
- `git init` → [Initialize local repository](05-GIT-GITHUB.md#02-initialize-local-repository)
- `git log` → [Create stage and commit](05-GIT-GITHUB.md#03-create-stage-and-commit)
- `git merge` → [Merge feature into main branch](05-GIT-GITHUB.md#08-merge-feature-into-main-branch)
- `git pull` → [Fetch and pull changes](05-GIT-GITHUB.md#21-fetch-and-pull-changes)
- `git push` → [Push first commit to GitHub](05-GIT-GITHUB.md#17-push-first-commit-to-github)
- `git remote` → [Connect local repository to remote](05-GIT-GITHUB.md#16-connect-local-repository-to-remote)
- `git restore` → [Unstage a tracked file](05-GIT-GITHUB.md#12-unstage-a-tracked-file)
- `git status` → [Initialize local repository](05-GIT-GITHUB.md#02-initialize-local-repository)
- `grep` → [Search text using grep](02-LINUX.md#27-search-text-using-grep)
- `head` → [Read first or last lines](02-LINUX.md#23-read-first-or-last-lines)
- `ip address` → [Check connectivity](01-VIRTUAL-LAB.md#05-check-connectivity)
- `json.dump` → [Write modified JSON to file](07-DATA-PARSING.md#05-write-modified-json-to-file)
- `json.load` → [Read JSON file and extract token fields](07-DATA-PARSING.md#03-read-json-file-and-extract-token-fields)
- `ln -s` → [Create soft symbolic link](02-LINUX.md#45-create-soft-symbolic-link)
- `ls` → [Find lab folders](01-VIRTUAL-LAB.md#02-find-lab-folders)
- `mkdir` → [Create a directory and empty file](02-LINUX.md#04-create-a-directory-and-empty-file)
- `mv` → [Copy and move files](02-LINUX.md#08-copy-and-move-files)
- `passwd` → [Search text using grep](02-LINUX.md#27-search-text-using-grep)
- `ping` → [Get command help](02-LINUX.md#03-get-command-help)
- `pip` → [Check Python installation](04-PYTHON-TOOLS.md#01-check-python-installation)
- `ps` → [View processes](02-LINUX.md#37-view-processes)
- `pwd` → [Find lab folders](01-VIRTUAL-LAB.md#02-find-lab-folders)
- `readlink` → [Create soft symbolic link](02-LINUX.md#45-create-soft-symbolic-link)
- `rm` → [Delete file or empty folder](02-LINUX.md#11-delete-file-or-empty-folder)
- `scp` → [Secure copy Windows to DEVASC](02-LINUX.md#42-secure-copy-windows-to-devasc)
- `sed` → [Extract only latency for one IP](02-LINUX.md#35-extract-only-latency-for-one-ip)
- `shutdown` → [Save state or shut down](01-VIRTUAL-LAB.md#07-save-state-or-shut-down)
- `sort` → [Show unique values and frequencies](02-LINUX.md#55-show-unique-values-and-frequencies)
- `stat` → [Inspect file permissions](02-LINUX.md#13-inspect-file-permissions)
- `tail` → [Read first or last lines](02-LINUX.md#23-read-first-or-last-lines)
- `touch` → [Create a directory and empty file](02-LINUX.md#04-create-a-directory-and-empty-file)
- `unlink` → [Validate dangling link and remove link](02-LINUX.md#46-validate-dangling-link-and-remove-link)
- `urlencode` → [Encode repeated points with doseq](09-REST-API-PYTHON.md#13-encode-repeated-points-with-doseq)
- `vi` → [Edit file using vi](02-LINUX.md#25-edit-file-using-vi)
- `wc` → [Read first or last lines](02-LINUX.md#23-read-first-or-last-lines)
- `yaml.safe_load` → [Read YAML and extract fields](07-DATA-PARSING.md#10-read-yaml-and-extract-fields)
