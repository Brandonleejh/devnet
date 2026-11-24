[Back to main index](README.md)

# Linux command workflows

**Source:** Lab 1.2.2, pp. 1–15; Sample Lab Test, section 1

All commands run in Bash in DEVASC unless marked Windows. Use real paths and IPs from the task. Destructive commands are examples for disposable files only.

## Task index

- [01 Where am I and what files exist](#01-where-am-i-and-what-files-exist)
- [02 Navigate absolute and relative paths](#02-navigate-absolute-and-relative-paths)
- [03 Get command help](#03-get-command-help)
- [04 Create a directory and empty file](#04-create-a-directory-and-empty-file)
- [05 Create or truncate a file deliberately](#05-create-or-truncate-a-file-deliberately)
- [06 Create a text file and append](#06-create-a-text-file-and-append)
- [07 Write multiple lines](#07-write-multiple-lines)
- [08 Copy and move files](#08-copy-and-move-files)
- [09 Copy a whole folder](#09-copy-a-whole-folder)
- [10 Move to another folder](#10-move-to-another-folder)
- [11 Delete file or empty folder](#11-delete-file-or-empty-folder)
- [12 Recursively remove a directory](#12-recursively-remove-a-directory)
- [13 Inspect file permissions](#13-inspect-file-permissions)
- [14 Allow only owner read and write](#14-allow-only-owner-read-and-write)
- [15 Set any numeric permission](#15-set-any-numeric-permission)
- [16 Change symbolic permissions](#16-change-symbolic-permissions)
- [17 Make shell script executable](#17-make-shell-script-executable)
- [18 Change owner or group](#18-change-owner-or-group)
- [19 Directory permissions](#19-directory-permissions)
- [20 Redirect output or errors](#20-redirect-output-or-errors)
- [21 Pipe and display output](#21-pipe-and-display-output)
- [22 Combine commands on one line](#22-combine-commands-on-one-line)
- [23 Read first or last lines](#23-read-first-or-last-lines)
- [24 Find files and use wildcards](#24-find-files-and-use-wildcards)
- [25 Edit file using vi](#25-edit-file-using-vi)
- [26 Edit with nano or VS Code](#26-edit-with-nano-or-vs-code)
- [27 Search text using grep](#27-search-text-using-grep)
- [28 Match start end or pattern](#28-match-start-end-or-pattern)
- [29 Match literal IP or alternate words](#29-match-literal-ip-or-alternate-words)
- [30 Extract a field with awk and cut](#30-extract-a-field-with-awk-and-cut)
- [31 Inspect network configuration](#31-inspect-network-configuration)
- [32 Ping exact count](#32-ping-exact-count)
- [33 Ping specific payload size](#33-ping-specific-payload-size)
- [34 Ping both IPs on one line and append](#34-ping-both-ips-on-one-line-and-append)
- [35 Extract only latency for one IP](#35-extract-only-latency-for-one-ip)
- [36 Ping with numeric output and timeout](#36-ping-with-numeric-output-and-timeout)
- [37 View processes](#37-view-processes)
- [38 Show first 10 process rows](#38-show-first-10-process-rows)
- [39 Show top 10 CPU or memory processes](#39-show-top-10-cpu-or-memory-processes)
- [40 Monitor processes live](#40-monitor-processes-live)
- [41 Check disks and memory](#41-check-disks-and-memory)
- [42 Secure copy Windows to DEVASC](#42-secure-copy-windows-to-devasc)
- [43 Check SSH and alternate SCP port](#43-check-ssh-and-alternate-scp-port)
- [44 Copy remote file or directory back](#44-copy-remote-file-or-directory-back)
- [45 Create soft symbolic link](#45-create-soft-symbolic-link)
- [46 Validate dangling link and remove link](#46-validate-dangling-link-and-remove-link)
- [47 Create hard link to file](#47-create-hard-link-to-file)
- [48 Manage apt packages](#48-manage-apt-packages)
- [49 Change own password](#49-change-own-password)
- [50 Date and shutdown](#50-date-and-shutdown)
- [51 Package installation upgrade and purge](#51-package-installation-upgrade-and-purge)
- [52 Inspect password status](#52-inspect-password-status)
- [53 Find exact word and count matches](#53-find-exact-word-and-count-matches)
- [54 Search multiple files recursively](#54-search-multiple-files-recursively)
- [55 Show unique values and frequencies](#55-show-unique-values-and-frequencies)
- [56 Get file metadata and count bytes](#56-get-file-metadata-and-count-bytes)
- [57 Inspect shell exit status](#57-inspect-shell-exit-status)
- [58 Extract latency including less-than output](#58-extract-latency-including-less-than-output)
- [59 Capture separate ping outputs and combine](#59-capture-separate-ping-outputs-and-combine)
- [60 Use current user and host info](#60-use-current-user-and-host-info)
- [61 Stop only an authorized process](#61-stop-only-an-authorized-process)
- [62 Read symbolic link and resolve target](#62-read-symbolic-link-and-resolve-target)
- [63 Search help for a specific option](#63-search-help-for-a-specific-option)
- [64 Check shell history or rerun previous command](#64-check-shell-history-or-rerun-previous-command)
- [65 Find files by type and permission](#65-find-files-by-type-and-permission)

## 01 Where am I and what files exist

**LAB**

```bash
pwd
ls
ls -l
ls -a
ls -lr
ls -lah
```

**Steps / notes:** -l long; -a hidden; -r reverse; -h human-readable sizes (with -l).

**Verify / expected:** pwd shows /home/devasc or your current directory.

## 02 Navigate absolute and relative paths

**LAB + EXTENDED**

```bash
cd ~/labs/devnet-src
cd python
cd ..
cd /
cd ~
cd -
```

**Steps / notes:** / is root; ~ home; . current; .. parent; cd - previous. Names are case-sensitive.

**Verify / expected:** pwd after each command.

## 03 Get command help

**LAB**

```bash
man ls
# q exits man
ping --help
ls --help
```

**Steps / notes:** Use man ping for flags not shown in the lab; space advances, q quits.

**Verify / expected:** Read SYNOPSIS and OPTIONS.

## 04 Create a directory and empty file

**SAMPLE TEST**

```bash
mkdir -p ~/samplelab
touch ~/samplelab/testfile
```

**Steps / notes:** -p creates missing parents; touch creates a missing file but does not empty an existing one.

**Verify / expected:** ls -ld ~/samplelab; ls -l ~/samplelab/testfile

## 05 Create or truncate a file deliberately

**EXTENDED**

```bash
: > testfile
```

**Steps / notes:** This overwrites existing content with zero bytes; only use when asked.

**Verify / expected:** wc -c testfile returns 0.

## 06 Create a text file and append

**LAB**

```bash
echo "First line" > notes.txt
echo "Second line" >> notes.txt
cat notes.txt
```

**Steps / notes:** > replaces; >> appends.

**Verify / expected:** Two lines displayed.

## 07 Write multiple lines

**EXTENDED**

```bash
printf "%s\n" "R1" "R2" "S1" > devices.txt
```

**Steps / notes:** printf is predictable for newline formatting.

**Verify / expected:** cat devices.txt

## 08 Copy and move files

**LAB + EXTENDED**

```bash
cp notes.txt copy.txt
mv copy.txt renamed.txt
cp -i notes.txt renamed.txt
```

**Steps / notes:** cp copies; mv renames or moves; -i asks before overwrite.

**Verify / expected:** ls -l

## 09 Copy a whole folder

**EXTENDED**

```bash
cp -r ~/samplelab ~/samplelab-backup
```

**Steps / notes:** -r recursive; existing destination changes nesting behavior.

**Verify / expected:** ls -R ~/samplelab-backup

## 10 Move to another folder

**LAB**

```bash
mv renamed.txt ~/Documents/
```

**Steps / notes:** Destination must exist if it ends with slash.

**Verify / expected:** ls -l ~/Documents/renamed.txt

## 11 Delete file or empty folder

**LAB + EXTENDED**

```bash
rm -i renamed.txt
mkdir emptydir
rmdir emptydir
```

**Steps / notes:** rm permanently removes; rmdir only empty directories.

**Verify / expected:** ls

## 12 Recursively remove a directory

**SAMPLE TEST**

```bash
ls -ld ~/samplelab
# After confirming path and required work:
rm -r ~/samplelab
```

**Steps / notes:** WARNING: deletes the directory and everything inside. Do not run until the task requests cleanup. Avoid -f unless necessary.

**Verify / expected:** test ! -e ~/samplelab && echo removed

## 13 Inspect file permissions

**LAB + EXTENDED**

```bash
ls -l notes.txt
stat -c "%A %a %U %G %n" notes.txt
```

**Steps / notes:** First character: - file, d directory, l link. Next triplets: owner/group/other. r=4, w=2, x=1.

**Verify / expected:** Example -rw------- means mode 600.

## 14 Allow only owner read and write

**SAMPLE TEST**

```bash
chmod 600 testfile
ls -l testfile
```

**Steps / notes:** Equivalent chmod u=rw,go= testfile. No execute for anyone.

**Verify / expected:** -rw-------

## 15 Set any numeric permission

**EXTENDED**

```bash
chmod 640 notes.txt
chmod 644 notes.txt
chmod 755 notes.txt
```

**Steps / notes:** Each digit is sum of r=4,w=2,x=1: 0 none;1 x;2 w;3 wx;4 r;5 rx;6 rw;7 rwx. 640=owner rw, group r, others none.

**Verify / expected:** stat -c %a notes.txt

## 16 Change symbolic permissions

**LAB + EXTENDED**

```bash
chmod u+x script.sh
chmod g-w notes.txt
chmod o= notes.txt
```

**Steps / notes:** u owner, g group, o other, a all; + add, - remove, = replace.

**Verify / expected:** ls -l

## 17 Make shell script executable

**LAB + EXTENDED**

```bash
printf "#!/bin/bash\nls ../Desktop\n" > myfile.sh
chmod +x myfile.sh
./myfile.sh
```

**Steps / notes:** Shebang selects Bash. Run from intended directory; relative paths are relative to current working directory.

**Verify / expected:** Script lists Desktop when run from Documents.

## 18 Change owner or group

**LAB**

```bash
sudo chown root myfile.sh
sudo chown devasc:devasc myfile.sh
```

**Steps / notes:** Requires privilege. Only change the specified file.

**Verify / expected:** ls -l myfile.sh

## 19 Directory permissions

**EXTENDED**

```bash
mkdir -p private
chmod 700 private
```

**Steps / notes:** Directory x is traversal; r lists names; w with x permits creating/removing entries.

**Verify / expected:** ls -ld private

## 20 Redirect output or errors

**LAB + EXTENDED**

```bash
ls > listing.txt
ls >> listing.txt
ls missing 2> errors.txt
ls missing > combined.txt 2>&1
```

**Steps / notes:** 2> stderr; 2>&1 sends stderr to current stdout destination. Order matters.

**Verify / expected:** cat errors.txt

## 21 Pipe and display output

**LAB + EXTENDED**

```bash
ls -l | more
ls -l | tee listing.txt
ls -l | tee -a listing.txt
```

**Steps / notes:** Pipe passes stdout to stdin; tee displays and writes; -a appends.

**Verify / expected:** cat listing.txt

## 22 Combine commands on one line

**SAMPLE TEST + EXTENDED**

```bash
mkdir -p work && cd work; pwd
false || echo failed
(echo one; echo two) >> combined.txt
```

**Steps / notes:** ; always sequential; && only on success; || only on failure; parentheses group in subshell.

**Verify / expected:** cat combined.txt

## 23 Read first or last lines

**EXTENDED**

```bash
head -n 10 notes.txt
tail -n 5 notes.txt
wc -l notes.txt
```

**Steps / notes:** head first, tail last, wc -l counts newline characters.

**Verify / expected:** Compare with cat notes.txt.

## 24 Find files and use wildcards

**EXTENDED**

```bash
find ~/labs/devnet-src -name "*.py"
ls *.txt
```

**Steps / notes:** Quote find pattern so Bash does not expand it; shell glob * matches any characters.

**Verify / expected:** Paths of matching files.

## 25 Edit file using vi

**LAB**

```bash
vi notes.txt
```

**Steps / notes:** Press i to insert, Esc for command mode, :w to save, :q to quit, :wq to save/quit, :q! to discard, dd deletes line, yy copies line, p pastes. :w new.txt saves a copy.

**Verify / expected:** cat notes.txt

## 26 Edit with nano or VS Code

**EXTENDED**

```bash
nano notes.txt
# Ctrl+O Enter saves; Ctrl+X exits
# alternative: code notes.txt
```

**Steps / notes:** Use whichever editor is available.

**Verify / expected:** cat notes.txt

## 27 Search text using grep

**LAB + EXTENDED**

```bash
grep devasc /etc/passwd
grep -i devasc /etc/passwd
grep -n root /etc/passwd
grep -v root /etc/passwd
```

**Steps / notes:** -i ignore case, -n line number, -v inverse, -c count matching lines, -o matching portions only.

**Verify / expected:** Output contains matching lines.

## 28 Match start end or pattern

**LAB**

```bash
grep "^root" /etc/passwd
grep "false$" /etc/passwd
grep "d..m" /etc/passwd
grep "[8-9]" /etc/passwd
grep "[,]" /etc/passwd
grep "new*" /etc/passwd
```

**Steps / notes:** ^ start, $ end, . any character, [] character class, * zero or more of preceding pattern (not shell wildcard).

**Verify / expected:** Compare matching lines.

## 29 Match literal IP or alternate words

**EXTENDED**

```bash
grep -F "7.7.7.7" testfile
grep -E "error|failed" notes.txt
grep -E "[0-9]+" notes.txt
```

**Steps / notes:** -F literal, -E extended regex, + one or more, | alternation. Escape literal dots in regex.

**Verify / expected:** Check that unwanted lines are absent.

## 30 Extract a field with awk and cut

**EXTENDED**

```bash
cut -d: -f1 /etc/passwd
awk -F: '{print $1, $3}' /etc/passwd
```

**Steps / notes:** -d delimiter; -f field; awk $1 first field.

**Verify / expected:** Usernames and UID values.

## 31 Inspect network configuration

**LAB + EXTENDED**

```bash
ip address
ip -br address
ip route
hostname -I
```

**Steps / notes:** Look for inet addresses of active adapters; dummy0 is not necessarily host-reachable.

**Verify / expected:** Find reachable VM IP for SCP.

## 32 Ping exact count

**LAB + SAMPLE TEST**

```bash
ping -c 2 7.7.7.7
ping -c 4 www.cisco.com
```

**Steps / notes:** -c number of requests, not guaranteed replies. Ctrl+C stops a running ping. DNS resolves hostnames.

**Verify / expected:** Look at transmitted/received counts and time= fields.

## 33 Ping specific payload size

**SAMPLE TEST**

```bash
ping -c 2 -s 636 8.8.8.8
```

**Steps / notes:** -s is ICMP data payload, excluding ICMP/IP headers; output can show 644 reply bytes.

**Verify / expected:** Header should show 636 data bytes.

## 34 Ping both IPs on one line and append

**SAMPLE TEST**

```bash
(ping -c 2 7.7.7.7; ping -c 2 -s 636 8.8.8.8) >> ~/samplelab/testfile
```

**Steps / notes:** Use ; so second ping runs even when first fails. Folder/file must exist and be writable.

**Verify / expected:** cat ~/samplelab/testfile

## 35 Extract only latency for one IP

**SAMPLE TEST**

```bash
grep -F 'from 7.7.7.7:' ~/samplelab/testfile | grep -oE 'time[=<][0-9.]+ ms'
# Numbers only:
grep -F 'from 7.7.7.7:' ~/samplelab/testfile | sed -nE 's/.*time=([0-9.]+) ms.*/\1/p'
```

**Steps / notes:** Filter IP first, then latency; do not match summary time or the other IP. If reverse DNS appears, use ping -n when permitted. No output is expected if there are no replies.

**Verify / expected:** Illustrative output: time=12.4 ms (actual values vary).

## 36 Ping with numeric output and timeout

**EXTENDED**

```bash
ping -n -c 2 -W 2 7.7.7.7
```

**Steps / notes:** -n avoids name resolution for output; -W reply timeout seconds. Do not add flags if task specifies exact command constraints.

**Verify / expected:** Check loss and latency.

## 37 View processes

**LAB**

```bash
ps
ps -e
ps -ef
ps -e | more
```

**Steps / notes:** ps current terminal; -e all; -f full format.

**Verify / expected:** PID, TTY, TIME, CMD or full fields.

## 38 Show first 10 process rows

**SAMPLE TEST**

```bash
ps -e | head -n 11
```

**Steps / notes:** Includes one header plus 10 process rows. For exactly 10 rows without header use ps -e --no-headers | head -n 10.

**Verify / expected:** Count rows.

## 39 Show top 10 CPU or memory processes

**SAMPLE TEST + EXTENDED**

```bash
ps -eo pid,user,comm,%cpu,%mem --sort=-%cpu | head -n 11
ps -eo pid,user,comm,%cpu,%mem --sort=-%mem | head -n 11
```

**Steps / notes:** If asked top by CPU or memory, sort explicitly. ps CPU is lifetime average; top gives live activity. If asked processes owned by devasc, use ps -u devasc.

**Verify / expected:** Descending CPU or memory.

## 40 Monitor processes live

**EXTENDED**

```bash
top
```

**Steps / notes:** Press q to quit, P sort by CPU, M sort by memory.

**Verify / expected:** Live process display.

## 41 Check disks and memory

**EXTENDED**

```bash
df -h
du -sh ~/labs
free -h
```

**Steps / notes:** df filesystem free space; du directory usage; free memory.

**Verify / expected:** Human-readable totals.

## 42 Secure copy Windows to DEVASC

**SAMPLE TEST**

```bash
scp "C:\Users\YOURNAME\Downloads\file.txt" devasc@VM_IP:/home/devasc/
```

**Steps / notes:** Run in Windows PowerShell, not Bash. Replace VM_IP and filename. On VM check ip address and SSH service; host must reach VM. Accept host fingerprint only after verification, then enter authorized password.

**Verify / expected:** On VM: ls -l ~/file.txt; cat ~/file.txt

## 43 Check SSH and alternate SCP port

**EXTENDED**

```bash
sudo systemctl status ssh
# If instructor permits and installed:
# sudo systemctl start ssh
```

**Steps / notes:** If NAT blocks host access, use instructor-approved bridged/host-only network or NAT forwarding. Windows example: scp -P 2222 file.txt devasc@127.0.0.1:/home/devasc/ only when host port 2222 is forwarded to VM 22.

**Verify / expected:** From Windows: Test-NetConnection VM_IP -Port 22

## 44 Copy remote file or directory back

**EXTENDED**

```bash
scp devasc@VM_IP:/home/devasc/file.txt .
scp -r devasc@VM_IP:/home/devasc/samplelab .
```

**Steps / notes:** Run on receiving host. -P uppercase sets port; -r recursive.

**Verify / expected:** Check local files.

## 45 Create soft symbolic link

**SAMPLE TEST**

```bash
ln -s ~/samplelab ~/linkedfolder
ls -ld ~/linkedfolder
readlink ~/linkedfolder
ls -l ~/linkedfolder/testfile
```

**Steps / notes:** First argument target, second link. linkedfolder must not already exist. A symbolic link is not a copied directory.

**Verify / expected:** cat ~/linkedfolder/testfile

## 46 Validate dangling link and remove link

**SAMPLE TEST**

```bash
rm -r ~/samplelab
ls -ld ~/linkedfolder
test -L ~/linkedfolder && echo link-exists
test ! -e ~/linkedfolder/testfile && echo target-missing
unlink ~/linkedfolder
```

**Steps / notes:** Only after required verification. Link remains after target deleted. Remove link without trailing slash.

**Verify / expected:** ls -ld ~/linkedfolder should report no such file.

## 47 Create hard link to file

**EXTENDED**

```bash
touch original.txt
ln original.txt hardlink.txt
ls -li original.txt hardlink.txt
```

**Steps / notes:** Hard links share inode, generally same filesystem and not directories. Deleting original name leaves other link usable.

**Verify / expected:** Inode numbers match.

## 48 Manage apt packages

**LAB**

```bash
sudo apt-get update
apt-cache search speed test
apt-cache show PACKAGE
```

**Steps / notes:** Update refreshes package index, not all installed packages. Replace PACKAGE. Install with sudo apt-get install PACKAGE; remove with sudo apt-get remove PACKAGE only if asked.

**Verify / expected:** Check output for package name.

## 49 Change own password

**LAB**

```bash
passwd
```

**Steps / notes:** Do not change lab account password unless instructed. Follow prompts; typing password is invisible.

**Verify / expected:** Password updated successfully.

## 50 Date and shutdown

**LAB**

```bash
date
# sudo shutdown +1 "Come back soon!"
# sudo shutdown -c
```

**Steps / notes:** Shutdown examples commented to prevent accidental execution. -c cancels scheduled shutdown.

**Verify / expected:** date displays system time.

## 51 Package installation upgrade and purge

**LAB**

```bash
sudo apt-get install speedtest-cli
# Run only if requested: speedtest-cli
# sudo apt-get upgrade
# sudo apt-get purge speedtest-cli
```

**Steps / notes:** Lab uses speedtest-cli; upgrade can change many installed dependencies and is not recommended during test unless instructed. purge removes package and its system configuration.

**Verify / expected:** dpkg -l speedtest-cli; command -v speedtest-cli

## 52 Inspect password status

**LAB**

```bash
passwd -S
man passwd
```

**Steps / notes:** Fields: login, status (P usable password, L locked, NP no password), last change, min days, max days, warning days, inactivity days. q exits manual.

**Verify / expected:** Read values from your account; do not change password unnecessarily.

## 53 Find exact word and count matches

**EXTENDED**

```bash
grep -w root /etc/passwd
grep -c root /etc/passwd
grep -o root /etc/passwd | wc -l
```

**Steps / notes:** -w whole word; -c counts matching lines rather than occurrences. -o outputs each match.

**Verify / expected:** Counts can differ.

## 54 Search multiple files recursively

**EXTENDED**

```bash
grep -rn --include="*.py" "requests" ~/labs/devnet-src
```

**Steps / notes:** -r recursive, -n line number; include filters file names.

**Verify / expected:** Path:line:text for matches.

## 55 Show unique values and frequencies

**EXTENDED**

```bash
sort devices.txt | uniq
sort devices.txt | uniq -c
sort devices.txt | uniq -c | sort -nr
```

**Steps / notes:** uniq only collapses adjacent duplicates; sort first. -nr numeric reverse.

**Verify / expected:** Counts sorted highest first.

## 56 Get file metadata and count bytes

**EXTENDED**

```bash
stat testfile
wc -c testfile
wc -w testfile
wc -l testfile
```

**Steps / notes:** wc -c counts bytes; -w words; -l newline characters.

**Verify / expected:** An empty file has zero bytes.

## 57 Inspect shell exit status

**EXTENDED**

```bash
ping -c 1 8.8.8.8
echo "$?"
```

**Steps / notes:** 0 means command succeeded; nonzero means failure. $? is overwritten by next command.

**Verify / expected:** 0 if ping succeeded.

## 58 Extract latency including less-than output

**EXTENDED**

```bash
grep -F 'from 7.7.7.7:' ~/samplelab/testfile | grep -oE 'time[=<][0-9.]+ ms'
```

**Steps / notes:** Some ping versions report time<1 ms. Preserve < to avoid claiming exact latency.

**Verify / expected:** Matching latency fields only.

## 59 Capture separate ping outputs and combine

**EXTENDED**

```bash
ping -n -c 2 7.7.7.7 > ping1.txt
ping -n -c 2 -s 636 8.8.8.8 > ping2.txt
cat ping1.txt ping2.txt >> testfile
```

**Steps / notes:** Alternative only if no one-line constraint. For sample use grouped one-liner.

**Verify / expected:** cat testfile

## 60 Use current user and host info

**EXTENDED**

```bash
whoami
id
hostname
uname -a
```

**Steps / notes:** id shows UID, GID and groups; hostname identifies system.

**Verify / expected:** Check you are on correct VM.

## 61 Stop only an authorized process

**EXTENDED**

```bash
ps -ef | grep PROCESS_NAME
# Once correct PID confirmed:
# kill PID
```

**Steps / notes:** Replace PROCESS_NAME and PID. kill sends TERM by default. Do not kill system or other users’ processes. Ctrl+C stops foreground command.

**Verify / expected:** Check ps again.

## 62 Read symbolic link and resolve target

**EXTENDED**

```bash
readlink ~/linkedfolder
readlink -f ~/linkedfolder
test -L ~/linkedfolder && echo symbolic-link
test -e ~/linkedfolder && echo target-exists
```

**Steps / notes:** -L detects dangling symlinks too; -e follows target.

**Verify / expected:** Both tests true only if link and target exist.

## 63 Search help for a specific option

**EXTENDED**

```bash
man ping
# Type /payload or /-s inside man, Enter, n for next result, q to quit
ping -h
```

**Steps / notes:** Use manual when an unseen flag is needed. Do not assume all utilities share same flags.

**Verify / expected:** Locate option description.

## 64 Check shell history or rerun previous command

**EXTENDED**

```bash
history | tail -n 10
```

**Steps / notes:** Up arrow retrieves earlier command. Avoid putting secrets in history. Do not rerun destructive commands without checking them.

**Verify / expected:** Recent commands displayed.

## 65 Find files by type and permission

**EXTENDED**

```bash
find ~/samplelab -type f -name "*.txt"
find ~/samplelab -type f -perm 600
```

**Steps / notes:** -type f regular file, -type d directory, -type l symlink. -perm 600 matches exact mode bits.

**Verify / expected:** Matching paths.
