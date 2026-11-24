[Back to main index](README.md)

# Virtual lab environment

**Source:** Lab 1.1.2, pp. 1–3



## Task index

- [01 Import and start DEVASC VM](#01-import-and-start-devasc-vm)
- [02 Find lab folders](#02-find-lab-folders)
- [03 Open and run a Python file](#03-open-and-run-a-python-file)
- [04 Check installed tools](#04-check-installed-tools)
- [05 Check connectivity](#05-check-connectivity)
- [06 Prepare GitHub account](#06-prepare-github-account)
- [07 Save state or shut down](#07-save-state-or-shut-down)
- [08 Other lab accounts](#08-other-lab-accounts)

## 01 Import and start DEVASC VM

**LAB**

**Steps / notes:** Install VirtualBox (or instructor-approved VMware). In VirtualBox choose File > Import Appliance, select the supplied appliance, review settings, Import, then Start. Accept the Packet Tracer license if prompted. Do not reimport a working VM during the test.

**Verify / expected:** Ubuntu desktop appears; open Terminal, VS Code, Chromium and Postman.

## 02 Find lab folders

**LAB**

```bash
cd ~/labs/devnet-src
pwd
ls -la
```

**Steps / notes:** The lab root is under the DEVASC home directory. Use Tab completion.

**Verify / expected:** Look for python, parsing, school-library and any folders created in previous labs.

## 03 Open and run a Python file

**LAB**

```bash
cd ~/labs/devnet-src/python
code .
python3 hello-world.py
```

**Steps / notes:** In VS Code: File > Open Folder, create/save a .py file, Terminal > New Terminal. If code is unavailable, use the desktop shortcut.

**Verify / expected:** Hello World! if the example script contains print("Hello World!").

## 04 Check installed tools

**EXTENDED**

```bash
python3 -V
which python3
git --version
which curl
which code
```

**Steps / notes:** The original lab uses Python 3.8.2; use the actual installed version, not a forced upgrade.

**Verify / expected:** Paths and versions appear.

## 05 Check connectivity

**EXTENDED**

```bash
ip address
ip route
getent hosts library.demo.local
curl -I http://library.demo.local
```

**Steps / notes:** The simulator is inside the lab environment; external internet is not necessarily required for it.

**Verify / expected:** Look for an IP address, default route and HTTP response.

## 06 Prepare GitHub account

**LAB**

**Steps / notes:** Sign in to GitHub before the assessment. Verify email, repository access and authentication. A personal access token may be needed for HTTPS Git pushes; do not put it in notes or source files.

**Verify / expected:** You can view your own repository and authenticate from the VM.

## 07 Save state or shut down

**LAB**

```bash
sudo shutdown -h now
# OR, to reboot instead:
# sudo reboot
```

**Steps / notes:** Only run shutdown when finished. VirtualBox Close > Save machine state resumes the existing session; power off is abrupt.

## 08 Other lab accounts

**LAB**

**Steps / notes:** Lab 1.1.2 also introduces Cisco DevNet and Webex accounts. Webex installation and messaging are not part of the stated nine-topic assessment list.
