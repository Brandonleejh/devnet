[Back to main index](README.md)

# Python programming essentials

**Source:** Lab 1.3.3, pp. 1–15; Lab 3.4.6, pp. 1–3

Code blocks marked python belong inside .py files or the interpreter. Bash commands belong in terminal. Python 3.8-compatible patterns.

## Task index

- [01 Start interpreter or run file](#01-start-interpreter-or-run-file)
- [02 Print values and arithmetic](#02-print-values-and-arithmetic)
- [03 Types and conversion](#03-types-and-conversion)
- [04 Compare values and Boolean conditions](#04-compare-values-and-boolean-conditions)
- [05 Format and concatenate strings](#05-format-and-concatenate-strings)
- [06 String cleanup, split, join and search](#06-string-cleanup-split-join-and-search)
- [07 Create and access a list](#07-create-and-access-a-list)
- [08 Add remove sort and slice list](#08-add-remove-sort-and-slice-list)
- [09 Create dictionary and add entries](#09-create-dictionary-and-add-entries)
- [10 Nested dictionary and list lookup](#10-nested-dictionary-and-list-lookup)
- [11 Loop dictionary and use safe defaults](#11-loop-dictionary-and-use-safe-defaults)
- [12 Input personal information](#12-input-personal-information)
- [13 If else VLAN comparison](#13-if-else-vlan-comparison)
- [14 If elif else ACL classification](#14-if-elif-else-acl-classification)
- [15 For loop and filter routers](#15-for-loop-and-filter-routers)
- [16 Range and numbered loops](#16-range-and-numbered-loops)
- [17 While loop and quit](#17-while-loop-and-quit)
- [18 Counter while loop](#18-counter-while-loop)
- [19 Define function and return value](#19-define-function-and-return-value)
- [20 Read text file line by line](#20-read-text-file-line-by-line)
- [21 Read file into list, skip blanks](#21-read-file-into-list-skip-blanks)
- [22 Write and append text file](#22-write-and-append-text-file)
- [23 Interactive append devices script](#23-interactive-append-devices-script)
- [24 Handle invalid numeric input](#24-handle-invalid-numeric-input)
- [25 Filter and sort records](#25-filter-and-sort-records)
- [26 Check script syntax and interpreter](#26-check-script-syntax-and-interpreter)
- [27 Count to user supplied limit repeatedly](#27-count-to-user-supplied-limit-repeatedly)
- [28 Build switch list using membership](#28-build-switch-list-using-membership)
- [29 Read whole file and split lines](#29-read-whole-file-and-split-lines)
- [30 Check file exists before opening](#30-check-file-exists-before-opening)
- [31 Tuple unpacking and multiple returns](#31-tuple-unpacking-and-multiple-returns)
- [32 Remove duplicate values while keeping order](#32-remove-duplicate-values-while-keeping-order)
- [33 Count matching values and calculate totals](#33-count-matching-values-and-calculate-totals)
- [34 Read CSV structured data](#34-read-csv-structured-data)
- [35 Compare native VLAN and data VLAN as in lab](#35-compare-native-vlan-and-data-vlan-as-in-lab)
- [36 Append devices using original file open and close pattern](#36-append-devices-using-original-file-open-and-close-pattern)
- [37 Read file using explicit close and list append](#37-read-file-using-explicit-close-and-list-append)

## 01 Start interpreter or run file

**LAB**

```bash
python3 -V
python3
# In Python interpreter: quit()
# Back in Bash: python3 script.py
```

**Steps / notes:** Do not copy >>> or shell prompts. Save before running.

**Verify / expected:** Output from script.

## 02 Print values and arithmetic

**LAB**

```python
x = 3
print("Hello World!")
print(2+3, 10-4, 2*4, 20/5, 3**2)
print(7//2, 7%2)
```

**Steps / notes:** / float division; // floor division; % remainder; ** power.

**Verify / expected:** Hello World!, then 5 6 8 4.0 9; then 3 1.

## 03 Types and conversion

**LAB**

```python
n = 98
pi = 3.14
name = "R1"
active = True
print(type(n), type(pi), type(name), type(active))
print(int("42"), float("3.5"), str(n))
```

**Steps / notes:** int(3.75) truncates toward zero; 3.75 alone is float. input returns str.

**Verify / expected:** 42 3.5 98

## 04 Compare values and Boolean conditions

**LAB**

```python
x = 10
print(x == 10, x != 5, x >= 1, x <= 99)
print(x > 0 and x < 20)
print(not False)
```

**Steps / notes:** = assigns, == compares; and/or/not combine conditions.

**Verify / expected:** True values.

## 05 Format and concatenate strings

**LAB**

```python
name = "Cisco"
x = 22/7
print(name + " " + str(x))
print(f"{name}: {x:.2f}")
print("{:.2f}".format(x))
```

**Steps / notes:** Use str() before concatenating numbers; .2f two decimal places.

**Verify / expected:** Cisco: 3.14

## 06 String cleanup, split, join and search

**EXTENDED**

```python
s = "  R1,R2,S1  "
items = s.strip().split(",")
print(items)
print(" | ".join(items))
print(items[0].startswith("R"))
print(s.lower())
```

**Steps / notes:** strip removes leading/trailing whitespace; split returns list; join expects strings.

**Verify / expected:** ['R1', 'R2', 'S1']

## 07 Create and access a list

**LAB**

```python
hostnames = ["R1", "R2", "R3", "S1", "S2"]
print(hostnames[0], hostnames[-1], len(hostnames))
hostnames[0] = "RTR1"
del hostnames[3]
print(hostnames)
```

**Steps / notes:** Zero-based indexes; -1 last.

**Verify / expected:** RTR1, R2, R3, S2 after changes.

## 08 Add remove sort and slice list

**EXTENDED**

```python
devices = ["R2", "R1", "S1"]
devices.append("R3")
devices.insert(0, "R0")
devices.remove("S1")
last = devices.pop()
print(sorted(devices))
print(devices[:2], last)
```

**Steps / notes:** remove by value; pop by index (default last); sorted returns new list; sort mutates.

**Verify / expected:** Sorted list R0 R1 R2; last R3.

## 09 Create dictionary and add entries

**LAB**

```python
ipAddress = {"R1": "10.1.1.1", "R2": "10.2.2.1"}
print(ipAddress["R1"])
ipAddress["S1"] = "10.1.1.10"
if "R2" in ipAddress:
    print(ipAddress["R2"])
```

**Steps / notes:** Dictionary lookup by key, not numeric position.

**Verify / expected:** 10.1.1.1 and 10.2.2.1

## 10 Nested dictionary and list lookup

**LAB**

```python
ipAddress = {"R3": ["10.3.3.1", "10.3.3.2"]}
print(ipAddress["R3"][1])
data = {"devices": [{"name": "R1", "ip": "10.1.1.1"}]}
print(data["devices"][0]["ip"])
```

**Steps / notes:** Follow one key/index at a time.

**Verify / expected:** 10.3.3.2 and 10.1.1.1

## 11 Loop dictionary and use safe defaults

**EXTENDED**

```python
d = {"R1": "10.1.1.1", "R2": "10.2.2.1"}
for name, ip in d.items():
    print(name, ip)
print(d.get("R3", "Not found"))
d.pop("R2", None)
```

**Steps / notes:** keys(), values(), items(); get prevents missing-key exception.

**Verify / expected:** Two rows then Not found.

## 12 Input personal information

**LAB**

```python
first = input("First name: ")
last = input("Last name: ")
location = input("Location: ")
age = input("Age: ")
print(f"{first} {last} lives in {location} and is {age} years old.")
```

**Steps / notes:** Use int(input(...)) only if arithmetic needed.

**Verify / expected:** Sentence with entered values.

## 13 If else VLAN comparison

**LAB**

```python
vlan = input("VLAN ID: ")
if vlan == "1":
    print("Default VLAN")
else:
    print("Not default VLAN")
```

**Steps / notes:** input is string; compare with "1" or cast.

**Verify / expected:** Input 1 prints Default VLAN.

## 14 If elif else ACL classification

**LAB**

```python
aclNum = int(input("IPv4 ACL number: "))
if 1 <= aclNum <= 99:
    print("Standard IPv4 ACL")
elif 100 <= aclNum <= 199:
    print("Extended IPv4 ACL")
else:
    print("Outside lab ranges")
```

**Steps / notes:** Uses the ranges in Lab 1.3.3; Cisco also has additional numbered ranges not covered by this example.

**Verify / expected:** 10 standard; 110 extended; 200 outside lab ranges.

## 15 For loop and filter routers

**LAB**

```python
devices = ["R1", "R2", "S1", "S2"]
routers = []
for device in devices:
    if device.startswith("R"):
        routers.append(device)
print(routers)
```

**Steps / notes:** Indent four spaces under each block.

**Verify / expected:** ['R1', 'R2']

## 16 Range and numbered loops

**LAB + EXTENDED**

```python
for i in range(1, 6):
    print(i)
for i, name in enumerate(["R1", "S1"], start=1):
    print(i, name)
```

**Steps / notes:** range stop excluded; range(1,6) prints 1..5.

**Verify / expected:** 1–5 then numbered device names.

## 17 While loop and quit

**LAB**

```python
while True:
    text = input("Device (q to quit): ").strip()
    if text.lower() in ("q", "quit"):
        break
    if not text:
        continue
    print(text)
```

**Steps / notes:** break exits; continue restarts loop.

**Verify / expected:** Type q to return to shell.

## 18 Counter while loop

**LAB**

```python
i = 1
while i <= 5:
    print(i)
    i += 1
```

**Steps / notes:** Remember increment or infinite loop.

**Verify / expected:** 1 through 5.

## 19 Define function and return value

**LAB**

```python
def myCity(city):
    print("I live in " + city + ".")

def add(a, b):
    return a + b

myCity("Singapore")
print(add(2, 3))
```

**Steps / notes:** Function body runs when called. return supplies a value; print only displays.

**Verify / expected:** I live in Singapore. then 5.

## 20 Read text file line by line

**LAB**

```python
with open("devices.txt", "r") as f:
    for item in f:
        print(item.strip())
```

**Steps / notes:** with closes file automatically; relative path from current working directory.

**Verify / expected:** One device per line.

## 21 Read file into list, skip blanks

**LAB + EXTENDED**

```python
with open("devices.txt") as f:
    devices = [line.strip() for line in f if line.strip()]
print(devices)
```

**Steps / notes:** Equivalent to loop and append; filter empty lines.

**Verify / expected:** List of devices.

## 22 Write and append text file

**LAB**

```python
with open("output.txt", "w") as f:
    f.write("R1\n")
with open("output.txt", "a") as f:
    f.write("S1\n")
```

**Steps / notes:** w overwrites; a appends; write requires string.

**Verify / expected:** cat output.txt in terminal shows two lines.

## 23 Interactive append devices script

**LAB**

```python
while True:
    device = input("Device (exit to stop): ").strip()
    if device.lower() == "exit":
        break
    if device:
        with open("devices.txt", "a") as f:
            f.write(device + "\n")
```

**Steps / notes:** Lab file-access challenge: append device names until user exits.

**Verify / expected:** Read devices.txt afterwards.

## 24 Handle invalid numeric input

**EXTENDED**

```python
try:
    n = int(input("Number: "))
    print(n * 2)
except ValueError:
    print("Enter an integer")
```

**Steps / notes:** Catch specific exception; do not hide unrelated errors.

**Verify / expected:** Input abc prints Enter an integer.

## 25 Filter and sort records

**EXTENDED**

```python
books = [{"title": "B", "id": 2}, {"title": "A", "id": 1}]
print(sorted(books, key=lambda b: b["title"]))
print([b for b in books if b["id"] > 1])
```

**Steps / notes:** key chooses sorting field. Useful for JSON responses.

**Verify / expected:** A before B; filtered list contains B.

## 26 Check script syntax and interpreter

**EXTENDED**

```bash
python3 -m py_compile script.py
python3 script.py
```

**Steps / notes:** First checks syntax without running the script; runtime errors require execution.

**Verify / expected:** No output from compile means syntax OK.

## 27 Count to user supplied limit repeatedly

**LAB**

```python
while True:
    x = input("Enter a number to count to: ")
    if x.lower() in ("q", "quit"):
        break
    x = int(x)
    y = 1
    while y <= x:
        print(y)
        y += 1
```

**Steps / notes:** Lab nested while exercise; outer loop repeats, inner counts.

**Verify / expected:** Input 3 prints 1, 2, 3 then prompts again.

## 28 Build switch list using membership

**LAB**

```python
devices = ["R1", "R2", "R3", "S1", "S2"]
switches = []
for item in devices:
    if "S" in item:
        switches.append(item)
print(switches)
```

**Steps / notes:** Lab membership test; use startswith("S") if task says begins with S rather than contains S.

**Verify / expected:** ['S1', 'S2']

## 29 Read whole file and split lines

**EXTENDED**

```python
with open("devices.txt", "r") as f:
    text = f.read()
print(text.splitlines())
```

**Steps / notes:** read entire string; splitlines removes newline delimiters.

**Verify / expected:** List of lines.

## 30 Check file exists before opening

**EXTENDED**

```python
from pathlib import Path
p = Path("devices.txt")
if p.is_file():
    print(p.read_text())
else:
    print("File not found")
```

**Steps / notes:** Path works with relative and absolute filenames.

**Verify / expected:** File content or message.

## 31 Tuple unpacking and multiple returns

**EXTENDED**

```python
def coordinates():
    return 200, 1.3, 103.8
status, lat, lng = coordinates()
print(status, lat, lng)
```

**Steps / notes:** Tuple is immutable; multiple return values form tuple.

**Verify / expected:** 200 1.3 103.8

## 32 Remove duplicate values while keeping order

**EXTENDED**

```python
devices = ["R1", "R2", "R1", "S1"]
unique = list(dict.fromkeys(devices))
print(unique)
```

**Steps / notes:** Python 3.8 dict preserves insertion order. set also deduplicates but not ordered.

**Verify / expected:** ['R1', 'R2', 'S1']

## 33 Count matching values and calculate totals

**EXTENDED**

```python
values = [10, 20, 30]
print(sum(values), min(values), max(values))
print(sum(values) / len(values))
```

**Steps / notes:** Guard against empty list before min/max/average.

**Verify / expected:** 60 10 30; 20.0

## 34 Read CSV structured data

**EXTENDED**

```python
import csv
with open("devices.csv", newline="") as f:
    for row in csv.DictReader(f):
        print(row["name"], row["ip"])
```

**Steps / notes:** Only if CSV given; first row contains field names. Not a listed parsing lab format.

**Verify / expected:** Rows from file.

## 35 Compare native VLAN and data VLAN as in lab

**LAB**

```python
nativeVLAN = 1
dataVLAN = 100
if nativeVLAN == dataVLAN:
    print("The native VLAN and the data VLAN are the same.")
else:
    print("The native VLAN and the data VLAN are different.")
```

**Steps / notes:** Change both variables to 1 to test the other branch.

**Verify / expected:** Different for 1 and 100; same for 1 and 1.

## 36 Append devices using original file open and close pattern

**LAB**

```python
file = open("devices.txt", "a")
while True:
    newItem = input("Enter device name: ")
    if newItem == "exit":
        print("All done!")
        break
    file.write(newItem + "\n")
file.close()
```

**Steps / notes:** Matches lab challenge. Prefer with open in your own applications so files close even on exceptions.

**Verify / expected:** Enter names then exit; cat devices.txt confirms appended lines.

## 37 Read file using explicit close and list append

**LAB**

```python
devices = []
file = open("devices.txt", "r")
for item in file:
    item = item.strip()
    devices.append(item)
file.close()
print(devices)
```

**Steps / notes:** Lab uses explicit close; with open is an equivalent safer pattern.

**Verify / expected:** List of device strings.
