[Back to main index](README.md)

# Python development tools

**Source:** Lab 3.1.12, pp. 1–5



## Task index

- [01 Check Python installation](#01-check-python-installation)
- [02 Create and activate virtual environment](#02-create-and-activate-virtual-environment)
- [03 Install packages inside active environment](#03-install-packages-inside-active-environment)
- [04 Inspect installed packages](#04-inspect-installed-packages)
- [05 Export requirements](#05-export-requirements)
- [06 Recreate environment from requirements](#06-recreate-environment-from-requirements)
- [07 Deactivate and reactivate](#07-deactivate-and-reactivate)
- [08 Fix ModuleNotFoundError](#08-fix-modulenotfounderror)
- [09 Run script using explicit venv interpreter](#09-run-script-using-explicit-venv-interpreter)
- [10 Exclude virtual environment and secrets from Git](#10-exclude-virtual-environment-and-secrets-from-git)
- [11 Install a specific package version](#11-install-a-specific-package-version)
- [12 Check differences between virtual and system environments](#12-check-differences-between-virtual-and-system-environments)

## 01 Check Python installation

**LAB + EXTENDED**

```bash
python3 -V
which python3
python3 -m pip --version
```

**Steps / notes:** Use python3 -m pip to match the interpreter.

**Verify / expected:** Version and path.

## 02 Create and activate virtual environment

**LAB**

```bash
cd ~/labs/devnet-src/python
python3 -m venv devfun
source devfun/bin/activate
```

**Steps / notes:** Creates isolated packages; prompt begins (devfun).

**Verify / expected:** which python; python -m pip freeze

## 03 Install packages inside active environment

**LAB + EXTENDED**

```bash
python -m pip install requests PyYAML faker
```

**Steps / notes:** Import names: requests, yaml, faker. Internet or cached packages may be required. Install only needed packages.

**Verify / expected:** python -c "import requests, yaml, faker; print("OK")"

## 04 Inspect installed packages

**LAB + EXTENDED**

```bash
pip3 freeze
python -m pip list
python -m pip show requests
python -m pip freeze | grep requests
```

**Steps / notes:** freeze prints pinned requirements; show displays details.

**Verify / expected:** requests==...

## 05 Export requirements

**LAB**

```bash
python -m pip freeze > requirements.txt
cat requirements.txt
```

**Steps / notes:** Run inside the intended environment. Review before sharing.

**Verify / expected:** Package==version lines.

## 06 Recreate environment from requirements

**LAB**

```bash
deactivate
python3 -m venv devnew
source devnew/bin/activate
python -m pip install -r requirements.txt
python -m pip freeze
```

**Steps / notes:** Compare output to requirements. Do not copy venv directories between systems.

**Verify / expected:** Dependencies installed.

## 07 Deactivate and reactivate

**LAB**

```bash
deactivate
source devfun/bin/activate
```

**Steps / notes:** Activation applies to current shell only.

**Verify / expected:** Prompt and which python change.

## 08 Fix ModuleNotFoundError

**EXTENDED**

```bash
which python3
python3 -m pip show requests
python3 -c "import requests; print(requests.__version__)"
```

**Steps / notes:** Activate correct venv and install missing package there. VS Code Command Palette > Python: Select Interpreter > devfun/bin/python.

**Verify / expected:** Import succeeds.

## 09 Run script using explicit venv interpreter

**EXTENDED**

```bash
~/labs/devnet-src/python/devfun/bin/python script.py
```

**Steps / notes:** Works without activating if path is correct.

**Verify / expected:** Script uses venv packages.

## 10 Exclude virtual environment and secrets from Git

**EXTENDED**

```bash
printf "devfun/\ndevnew/\n.venv/\n__pycache__/\n.env\n" > .gitignore
```

**Steps / notes:** Only create/overwrite .gitignore if appropriate; otherwise append. Already tracked files must be untracked separately.

**Verify / expected:** git status --short

## 11 Install a specific package version

**EXTENDED**

```bash
python -m pip install "requests==2.24.0"
python -m pip show requests
```

**Steps / notes:** Example version from lab output, not a recommendation to downgrade. Only pin if specified; use version appropriate to VM.

**Verify / expected:** Version: 2.24.0 if install succeeds.

## 12 Check differences between virtual and system environments

**LAB**

```bash
source devfun/bin/activate
python -m pip freeze | grep requests
deactivate
python3 -m pip freeze | grep requests
```

**Steps / notes:** Installed package versions may differ; use active environment for project dependencies.

**Verify / expected:** Two lists may differ.
