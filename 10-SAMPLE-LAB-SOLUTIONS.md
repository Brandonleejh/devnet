[Back to main index](README.md)

# Sample lab test walkthrough

**Source:** Sample Lab Test.docx, sections 1–5

The sample provides exact Linux requirements only. Other sections name labs, not specific questions; those exercises below are practice, not actual exam predictions. Run cleanup only after saving required evidence.

## Task index

- [01 1. Create folder and empty file](#01-1-create-folder-and-empty-file)
- [02 2. Ping two IPs on one line, append output](#02-2-ping-two-ips-on-one-line-append-output)
- [03 3. Display only 7.7.7.7 latency](#03-3-display-only-7777-latency)
- [04 4. Owner read/write only](#04-4-owner-readwrite-only)
- [05 5. View top 10 processes](#05-5-view-top-10-processes)
- [06 6. Securely copy a Windows file to DEVASC](#06-6-securely-copy-a-windows-file-to-devasc)
- [07 7. Create symbolic link and verify access](#07-7-create-symbolic-link-and-verify-access)
- [08 8. Recursively delete target and validate missing file](#08-8-recursively-delete-target-and-validate-missing-file)
- [09 9. Remove symbolic link](#09-9-remove-symbolic-link)
- [10 Python practice — parsing](#10-python-practice--parsing)
- [11 API practice — School Library](#11-api-practice--school-library)
- [12 GitHub practice — branch merge push](#12-github-practice--branch-merge-push)
- [13 Optional Webex Teams extra](#13-optional-webex-teams-extra)
- [14 Suggested 50-minute strategy](#14-suggested-50-minute-strategy)

## 01 1. Create folder and empty file

**SAMPLE TEST**

```bash
mkdir -p ~/samplelab
touch ~/samplelab/testfile
ls -l ~/samplelab/testfile
```

**Steps / notes:** If file already exists and must be empty, confirm then use : > ~/samplelab/testfile.

**Verify / expected:** Size 0 for new file.

## 02 2. Ping two IPs on one line, append output

**SAMPLE TEST**

```bash
(ping -n -c 2 7.7.7.7; ping -n -c 2 -s 636 8.8.8.8) >> ~/samplelab/testfile
```

**Steps / notes:** -n ensures numeric IP output for the next task. Omit -n if examiner requires only listed flags. -s 636 payload; -c 2 each. Semicolon keeps second ping running even if first fails.

**Verify / expected:** cat ~/samplelab/testfile

## 03 3. Display only 7.7.7.7 latency

**SAMPLE TEST**

```bash
grep -F 'from 7.7.7.7:' ~/samplelab/testfile | grep -oE 'time[=<][0-9.]+ ms'
# If only numeric values required:
grep -F 'from 7.7.7.7:' ~/samplelab/testfile | sed -nE 's/.*time=([0-9.]+) ms.*/\1/p'
```

**Steps / notes:** This avoids other IP and summary time. If no echo reply, no measured latency exists. Do not invent results.

**Verify / expected:** Actual time values from saved output.

## 04 4. Owner read/write only

**SAMPLE TEST**

```bash
chmod 600 ~/samplelab/testfile
ls -l ~/samplelab/testfile
```

**Steps / notes:** 6=4+2; group 0; other 0.

**Verify / expected:** -rw-------

## 05 5. View top 10 processes

**SAMPLE TEST**

```bash
ps -e | head -n 11
# If top means highest CPU usage instead:
ps -eo pid,comm,%cpu --sort=-%cpu | head -n 11
```

**Steps / notes:** First prints 10 process rows plus header. Second sorts CPU. If requested owner devasc, use ps -u devasc.

**Verify / expected:** 10 process rows.

## 06 6. Securely copy a Windows file to DEVASC

**SAMPLE TEST**

```bash
scp "C:\Users\YOURNAME\Downloads\file.txt" devasc@VM_IP:/home/devasc/
```

**Steps / notes:** Run from Windows PowerShell. On VM find actual reachable IP with ip address; check SSH service and host connectivity. See Linux chapter SCP use cases.

**Verify / expected:** On VM: ls -l ~/file.txt

## 07 7. Create symbolic link and verify access

**SAMPLE TEST**

```bash
ln -s ~/samplelab ~/linkedfolder
ls -ld ~/linkedfolder
cat ~/linkedfolder/testfile
```

**Steps / notes:** Target first; link second. Link path must not already exist.

**Verify / expected:** Link arrow points at samplelab; file content accessible.

## 08 8. Recursively delete target and validate missing file

**SAMPLE TEST**

```bash
ls -ld ~/samplelab
rm -r ~/samplelab
ls -ld ~/linkedfolder
test ! -e ~/linkedfolder/testfile && echo file-missing
```

**Steps / notes:** WARNING: removes all target contents. Dangling link remains.

**Verify / expected:** file-missing; link itself still listed.

## 09 9. Remove symbolic link

**SAMPLE TEST**

```bash
unlink ~/linkedfolder
test ! -L ~/linkedfolder && echo link-removed
```

**Steps / notes:** Do not append trailing slash.

**Verify / expected:** link-removed

## 10 Python practice — parsing

**PRACTICE**

**Steps / notes:** Go to ~/labs/devnet-src/parsing. Use Data Parsing chapter to extract access_token and expires_in from JSON/YAML, convert JSON to YAML and back, and extract XML default-operation/test-option using namespace. Adapt field names to provided files.

**Verify / expected:** merge and set for lab XML; 1209600 seconds in lab sample JSON.

## 11 API practice — School Library

**PRACTICE**

**Steps / notes:** Use simulator docs or Postman: GET /books, login via POST /loginViaBasic Basic Auth, copy token, POST /books with X-API-KEY and valid JSON, GET new ID, use includeISBN=true & sortBy=author, DELETE only requested ID. See API chapter for curl/Python alternatives.

**Verify / expected:** 200 for lab successful operations; GET verifies changes.

## 12 GitHub practice — branch merge push

**PRACTICE**

**Steps / notes:** Create a disposable repo, configure identity, git init, create file, add/commit, create feature branch, edit and commit, checkout base branch, merge feature, inspect log, connect empty GitHub repo, push correct branch. See Git chapter for commands and conflict workflow.

**Verify / expected:** Clean working tree; correct files and commits on GitHub.

## 13 Optional Webex Teams extra

**OUTSIDE PROVIDED SCOPE**

**Steps / notes:** Sample lists Lab 8.6.7 Construct a Python Script to Manage Webex Teams. Not included in stated nine-topic test scope and source lab not provided. No unverified endpoint or token procedure is presented as course content. If instructor confirms, obtain that lab separately.

## 14 Suggested 50-minute strategy

**PRACTICE**

**Steps / notes:** First scan all tasks and note filenames, IDs and required evidence. Complete familiar Linux/Git tasks quickly; verify each. Use remaining time for Python/API scripts; save/run frequently. Reserve last few minutes to confirm required files, output and remote commits. Follow actual submission rules; open book does not automatically authorize live collaboration or external AI.
