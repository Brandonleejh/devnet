[Back to main index](README.md)

# Troubleshooting and lookup

**Source:** Derived from supplied labs; extended diagnostics



## Task index

- [01 No such file or directory](#01-no-such-file-or-directory)
- [02 Permission denied](#02-permission-denied)
- [03 Command not found](#03-command-not-found)
- [04 Ping no replies](#04-ping-no-replies)
- [05 SCP timeout or refused](#05-scp-timeout-or-refused)
- [06 Python SyntaxError or IndentationError](#06-python-syntaxerror-or-indentationerror)
- [07 Python NameError TypeError ValueError](#07-python-nameerror-typeerror-valueerror)
- [08 Python KeyError IndexError AttributeError](#08-python-keyerror-indexerror-attributeerror)
- [09 ModuleNotFoundError](#09-modulenotfounderror)
- [10 JSON YAML or XML parse failure](#10-json-yaml-or-xml-parse-failure)
- [11 HTTP 400 or 405](#11-http-400-or-405)
- [12 HTTP 401 or 403](#12-http-401-or-403)
- [13 HTTP 404 409 or 429](#13-http-404-409-or-429)
- [14 HTTP 500 or timeout](#14-http-500-or-timeout)
- [15 Git not a repository](#15-git-not-a-repository)
- [16 Git nothing to commit](#16-git-nothing-to-commit)
- [17 Git merge conflict](#17-git-merge-conflict)
- [18 Git push rejected or authentication failed](#18-git-push-rejected-or-authentication-failed)
- [19 Check current branch and latest commit](#19-check-current-branch-and-latest-commit)

## 01 No such file or directory

**EXTENDED**

```bash
pwd
ls -la
ls -l ~/labs/devnet-src
```

**Steps / notes:** Check current folder, exact spelling, case and extension. Quote spaces. Relative path depends on cwd.

**Verify / expected:** Correct file visible.

## 02 Permission denied

**EXTENDED**

```bash
ls -l FILE
ls -ld DIRECTORY
whoami
```

**Steps / notes:** Replace placeholders. Check owner and required permissions; use chmod only appropriate bits; sudo only authorized actions.

**Verify / expected:** Required action succeeds.

## 03 Command not found

**EXTENDED**

```bash
command -v python3
command -v git
command -v curl
```

**Steps / notes:** Check spelling and PATH; do not type Bash commands at Python >>> prompt.

**Verify / expected:** Executable path.

## 04 Ping no replies

**EXTENDED**

```bash
ip address
ip route
ping -c 2 8.8.8.8
```

**Steps / notes:** ICMP can be blocked even if web access works; check network settings as permitted.

**Verify / expected:** Real reply or report loss.

## 05 SCP timeout or refused

**EXTENDED**

```bash
ip address
sudo systemctl status ssh
```

**Steps / notes:** Timeout = reachability/firewall possible; refused = no listening service or wrong port; auth failed = credentials. Test from Windows.

**Verify / expected:** Reachable SSH port.

## 06 Python SyntaxError or IndentationError

**EXTENDED**

```bash
python3 -m py_compile script.py
```

**Steps / notes:** Inspect indicated line and previous line; colons after def/class/if/for/while; 4 spaces consistently; balanced quotes/brackets.

**Verify / expected:** Compile no errors.

## 07 Python NameError TypeError ValueError

**EXTENDED**

```bash
python3 script.py
```

**Steps / notes:** NameError undefined variable; TypeError wrong operand/arguments; ValueError invalid conversion. Use print(type(x)) and check input.

**Verify / expected:** Expected output.

## 08 Python KeyError IndexError AttributeError

**EXTENDED**

**Steps / notes:** Print structure or type; key spelling, index length, dictionary .get(), XML find() may return None.

**Verify / expected:** Correct extraction.

## 09 ModuleNotFoundError

**EXTENDED**

```bash
which python3
python3 -m pip show requests
```

**Steps / notes:** Use correct interpreter; install package in active environment; PyYAML imports yaml.

**Verify / expected:** Import succeeds.

## 10 JSON YAML or XML parse failure

**EXTENDED**

```bash
python3 -m json.tool myfile.json
```

**Steps / notes:** JSON double quotes, no trailing comma, true/false/null; YAML indentation spaces; XML balanced tags and correct namespace. API response may be HTML or empty; inspect status/body before .json().

**Verify / expected:** Parser succeeds.

## 11 HTTP 400 or 405

**EXTENDED**

**Steps / notes:** Check method, URL, path/query params, required payload types, Content-Type. In Postman raw JSON not text.

**Verify / expected:** Documented response.

## 12 HTTP 401 or 403

**EXTENDED**

**Steps / notes:** Renew token; copy full value; correct X-API-KEY header or documented auth type; confirm access. No extra quotes or whitespace.

**Verify / expected:** Authorized request succeeds.

## 13 HTTP 404 409 or 429

**EXTENDED**

**Steps / notes:** 404 path or ID missing; 409 possible duplicate ID/conflict; 429 rate limit, stop and respect retry instructions.

**Verify / expected:** Correct resource or free ID.

## 14 HTTP 500 or timeout

**EXTENDED**

**Steps / notes:** Check simulator status/network; inspect response; avoid repeatedly retrying writes because server may have applied them.

**Verify / expected:** Verify state with GET.

## 15 Git not a repository

**EXTENDED**

```bash
pwd
ls -a
git status
```

**Steps / notes:** cd into correct repository; git init only if new local repo required.

**Verify / expected:** Status works.

## 16 Git nothing to commit

**EXTENDED**

```bash
git status
git diff
git diff --cached
```

**Steps / notes:** Save file, stage intended changes; no new commit if no change.

**Verify / expected:** Staged changes shown.

## 17 Git merge conflict

**EXTENDED**

```bash
git status
git diff
```

**Steps / notes:** Edit conflicting files, remove markers, stage, commit. Abort only if intended.

**Verify / expected:** Clean status.

## 18 Git push rejected or authentication failed

**EXTENDED**

```bash
git remote -v
git branch
git fetch origin
git status
```

**Steps / notes:** Use correct branch, upstream and repo permission. Integrate remote changes before push; do not force by default.

**Verify / expected:** Remote shows expected commit.

## 19 Check current branch and latest commit

**EXTENDED**

```bash
git branch
git log -1 --oneline
git status --short
```

**Steps / notes:** Check branch before editing/merging/pushing.

**Verify / expected:** Expected branch and commit.
