[Back to main index](README.md)

# Emergency quick reference

**Source:** All supplied labs and sample test

Use Ctrl+F on task keywords; jump to a chapter for exact workflow. Commands are examples, not a single script to execute.

## Task index

- [01 Linux essentials](#01-linux-essentials)
- [02 Git essentials](#02-git-essentials)
- [03 Python environment essentials](#03-python-environment-essentials)
- [04 Python parsing essentials](#04-python-parsing-essentials)
- [05 API essentials](#05-api-essentials)
- [06 Python request essentials](#06-python-request-essentials)
- [07 Essential error lookup](#07-essential-error-lookup)

## 01 Linux essentials

**SAMPLE TEST**

```bash
pwd; ls -la
mkdir -p ~/samplelab
touch ~/samplelab/testfile
chmod 600 ~/samplelab/testfile
(ping -n -c 2 7.7.7.7; ping -n -c 2 -s 636 8.8.8.8) >> ~/samplelab/testfile
grep -F "from 7.7.7.7:" ~/samplelab/testfile | grep -oE "time=[0-9.]+ ms"
ps -e | head -n 11
ln -s ~/samplelab ~/linkedfolder
```

**Steps / notes:** Check path and permissions; for cleanup see sample chapter.

**Verify / expected:** Use cat and ls -l.

## 02 Git essentials

**LAB**

```bash
git status
git add FILE
git commit -m "MESSAGE"
git log --oneline
git checkout -b feature
# After feature edits and commit, checkout actual base branch:
git checkout master
git merge feature
git remote -v
git push -u origin master
```

**Steps / notes:** Replace FILE/MESSAGE, branch and remote as required. Git init or clone first if needed.

**Verify / expected:** git status; check GitHub.

## 03 Python environment essentials

**LAB + EXTENDED**

```bash
python3 -V
python3 -m venv devfun
source devfun/bin/activate
python -m pip install requests PyYAML faker
python -m pip freeze > requirements.txt
python3 script.py
```

**Steps / notes:** Only install needed packages; run from script directory.

**Verify / expected:** Import and execution succeed.

## 04 Python parsing essentials

**LAB**

```python
import json
import yaml
import xml.etree.ElementTree as ET
with open("myfile.json") as f:
    data = json.load(f)
print(data["expires_in"])
print(yaml.safe_dump(data))
with open("myfile.yaml") as f:
    y = yaml.safe_load(f)
print(json.dumps(y, indent=4))
root = ET.parse("myfile.xml").getroot()
print(root.tag)
```

**Steps / notes:** Run in parsing directory. Use full XML namespace example in Data Parsing.

**Verify / expected:** Expected fields printed.

## 05 API essentials

**LAB**

**Steps / notes:** Simulator base http://library.demo.local/api/v1; GET /books, GET /books/{id}, POST /loginViaBasic with Basic Auth, POST /books and DELETE /books/{id} with X-API-KEY. Postman Body raw JSON. Query: includeISBN=true, sortBy=author, author, page. Inspect status/body and verify with GET.

## 06 Python request essentials

**LAB + EXTENDED**

```python
import requests
r = requests.get("http://library.demo.local/api/v1/books", timeout=10)
print(r.status_code)
r.raise_for_status()
for book in r.json():
    print(book["title"])
```

**Steps / notes:** For POST use requests.post(url, headers=headers, json=payload); for GraphHopper use params and nested hits/paths.

**Verify / expected:** Book titles.

## 07 Essential error lookup

**LAB**

**Steps / notes:** Permission denied -> ls -l; file missing -> pwd/ls; missing package -> correct venv; KeyError -> inspect keys; 401 -> token; 400 -> payload; 404 -> endpoint/ID; Git push rejected -> fetch/status; conflict -> edit markers/add/commit. Full troubleshooting chapter has more.
