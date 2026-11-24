[Back to main index](README.md)

# Parse JSON, YAML and XML

**Source:** Lab 3.6.6, pp. 1–6; Sample Lab Test, section 2

Work in ~/labs/devnet-src/parsing. Files: myfile.xml, myfile.json, myfile.yaml; scripts: parsexml.py, parsejson.py, parseyaml.py. Examples use placeholder tokens, not lab credentials.

## Task index

- [01 Locate parsing files and check libraries](#01-locate-parsing-files-and-check-libraries)
- [02 Recognize JSON YAML and XML structures](#02-recognize-json-yaml-and-xml-structures)
- [03 Read JSON file and extract token fields](#03-read-json-file-and-extract-token-fields)
- [04 Parse JSON string and pretty print](#04-parse-json-string-and-pretty-print)
- [05 Write modified JSON to file](#05-write-modified-json-to-file)
- [06 Access nested JSON keys and arrays](#06-access-nested-json-keys-and-arrays)
- [07 Loop and filter JSON records](#07-loop-and-filter-json-records)
- [08 Convert JSON file to YAML output](#08-convert-json-file-to-yaml-output)
- [09 Save JSON as YAML file](#09-save-json-as-yaml-file)
- [10 Read YAML and extract fields](#10-read-yaml-and-extract-fields)
- [11 Convert YAML to JSON](#11-convert-yaml-to-json)
- [12 Parse XML with namespaces — lab script](#12-parse-xml-with-namespaces--lab-script)
- [13 Parse XML using namespace map](#13-parse-xml-using-namespace-map)
- [14 Parse XML without namespaces and iterate](#14-parse-xml-without-namespaces-and-iterate)
- [15 Change XML element and save](#15-change-xml-element-and-save)
- [16 Inspect unknown data and avoid missing keys](#16-inspect-unknown-data-and-avoid-missing-keys)
- [17 Validate files and troubleshoot parsing](#17-validate-files-and-troubleshoot-parsing)
- [18 Create small JSON practice fixture](#18-create-small-json-practice-fixture)
- [19 Create small YAML practice fixture](#19-create-small-yaml-practice-fixture)
- [20 Extract only selected JSON keys](#20-extract-only-selected-json-keys)
- [21 Parse XML namespaced config element attributes](#21-parse-xml-namespaced-config-element-attributes)
- [22 Print XML tree tags to diagnose namespace](#22-print-xml-tree-tags-to-diagnose-namespace)
- [23 Handle JSON or file errors](#23-handle-json-or-file-errors)
- [24 Compare file formats side by side](#24-compare-file-formats-side-by-side)
- [25 Extract list of records from YAML and write filtered JSON](#25-extract-list-of-records-from-yaml-and-write-filtered-json)

## 01 Locate parsing files and check libraries

**LAB**

```bash
cd ~/labs/devnet-src/parsing
ls -l
python3 -c "import json, yaml, xml.etree.ElementTree; print("OK")"
```

**Steps / notes:** json and ElementTree are standard library; PyYAML is external.

**Verify / expected:** OK or install missing PyYAML in appropriate environment.

## 02 Recognize JSON YAML and XML structures

**LAB**

```json
{"name": "R1", "enabled": true, "ports": [1, 2]}
```

**Steps / notes:** JSON object -> dict; array -> list; true/false/null -> True/False/None. YAML uses indentation and key: value; XML uses tags and attributes. JSON keys and strings require double quotes.

## 03 Read JSON file and extract token fields

**LAB**

```python
import json
with open("myfile.json", "r") as json_file:
    ourjson = json.load(json_file)
print(ourjson)
print("The access token is: {}".format(ourjson["access_token"]))
print("The token expires in {} seconds.".format(ourjson["expires_in"]))
```

**Steps / notes:** json.load(file object) parses file; do not print real tokens in shared logs.

**Verify / expected:** Lab example expires_in: 1209600 seconds.

## 04 Parse JSON string and pretty print

**EXTENDED**

```python
import json
raw = '{"name":"R1","enabled":true}'
data = json.loads(raw)
print(data["name"])
print(json.dumps(data, indent=4))
```

**Steps / notes:** loads string -> object; dumps object -> string. JSON true becomes Python True.

**Verify / expected:** R1 and indented JSON.

## 05 Write modified JSON to file

**EXTENDED**

```python
import json
with open("myfile.json") as f:
    data = json.load(f)
data["expires_in"] = 3600
with open("modified.json", "w") as f:
    json.dump(data, f, indent=4)
print("Saved")
```

**Steps / notes:** dump writes directly to file; use separate output unless asked overwrite.

**Verify / expected:** python3 -m json.tool modified.json

## 06 Access nested JSON keys and arrays

**EXTENDED**

```python
data = {"hits": [{"point": {"lat": 1.3, "lng": 103.8}}]}
print(data["hits"][0]["point"]["lat"])
print(data["hits"][0]["point"]["lng"])
```

**Steps / notes:** Dict -> list index -> dict -> dict. Check type and length when uncertain.

**Verify / expected:** 1.3 then 103.8

## 07 Loop and filter JSON records

**EXTENDED**

```python
import json
raw = '[{"id":1,"title":"Python"},{"id":2,"title":"Linux"}]'
books = json.loads(raw)
for book in books:
    if "Python" in book["title"]:
        print(book["id"], book["title"])
```

**Steps / notes:** Use the actual response structure; sometimes list is under a key such as items.

**Verify / expected:** 1 Python

## 08 Convert JSON file to YAML output

**LAB**

```python
import json
import yaml
with open("myfile.json") as f:
    ourjson = json.load(f)
print("---")
print(yaml.dump(ourjson))
```

**Steps / notes:** Lab prints YAML to terminal. --- marks YAML document start; optional for a single document.

**Verify / expected:** Key: value lines.

## 09 Save JSON as YAML file

**EXTENDED**

```python
import json
import yaml
with open("myfile.json") as f:
    data = json.load(f)
with open("converted.yaml", "w") as f:
    yaml.safe_dump(data, f, sort_keys=False, explicit_start=True)
```

**Steps / notes:** safe_dump handles ordinary data safely.

**Verify / expected:** cat converted.yaml

## 10 Read YAML and extract fields

**LAB**

```python
import yaml
with open("myfile.yaml", "r") as yaml_file:
    ouryaml = yaml.safe_load(yaml_file)
print(ouryaml)
print("The access token is {}".format(ouryaml["access_token"]))
print("The token expires in {} seconds.".format(ouryaml["expires_in"]))
```

**Steps / notes:** safe_load prevents arbitrary object construction.

**Verify / expected:** Dictionary then extracted values.

## 11 Convert YAML to JSON

**LAB + EXTENDED**

```python
import json
import yaml
with open("myfile.yaml") as f:
    data = yaml.safe_load(f)
print(json.dumps(data, indent=4))
with open("converted.json", "w") as f:
    json.dump(data, f, indent=4)
```

**Steps / notes:** Original lab prints JSON; file output is extended. YAML dates or other non-JSON types may need conversion.

**Verify / expected:** Indented JSON object.

## 12 Parse XML with namespaces — lab script

**LAB**

```python
import xml.etree.ElementTree as ET
import re
xml = ET.parse("myfile.xml")
root = xml.getroot()
ns = re.match(r"{.*}", root.tag).group(0)
editconf = root.find(f"{ns}edit-config")
defop = editconf.find(f"{ns}default-operation")
testop = editconf.find(f"{ns}test-option")
print(f"The default-operation contains: {defop.text}")
print(f"The test-option contains: {testop.text}")
```

**Steps / notes:** Lab root rpc has NETCONF namespace. ElementTree represents names as {namespace}tag. This regex assumes namespace exists.

**Verify / expected:** The default-operation contains: merge; The test-option contains: set.

## 13 Parse XML using namespace map

**EXTENDED**

```python
import xml.etree.ElementTree as ET
root = ET.parse("myfile.xml").getroot()
ns = {"nc": "urn:ietf:params:xml:ns:netconf:base:1.0"}
print(root.findtext("nc:edit-config/nc:default-operation", namespaces=ns))
print(root.findtext("nc:edit-config/nc:test-option", namespaces=ns))
print(root.get("message-id"))
```

**Steps / notes:** Prefix nc is chosen by script; URI must match source. Attributes via .get; text via .text or findtext.

**Verify / expected:** merge, set, 1.

## 14 Parse XML without namespaces and iterate

**EXTENDED**

```python
import xml.etree.ElementTree as ET
root = ET.fromstring('<devices><device id="1">R1</device><device id="2">S1</device></devices>')
for device in root.findall("device"):
    print(device.get("id"), device.text)
```

**Steps / notes:** fromstring parses XML string; parse reads file; findall returns matching children. Use .//device for descendants.

**Verify / expected:** 1 R1; 2 S1.

## 15 Change XML element and save

**EXTENDED**

```python
import xml.etree.ElementTree as ET
tree = ET.parse("myfile.xml")
root = tree.getroot()
ns = {"nc": "urn:ietf:params:xml:ns:netconf:base:1.0"}
el = root.find("nc:edit-config/nc:default-operation", ns)
if el is not None:
    el.text = "replace"
    tree.write("modified.xml", encoding="utf-8", xml_declaration=True)
```

**Steps / notes:** ElementTree may alter namespace prefixes while preserving URI. Do not overwrite original without instruction.

**Verify / expected:** Inspect modified.xml.

## 16 Inspect unknown data and avoid missing keys

**EXTENDED**

```python
data = {"hits": []}
print(type(data))
print(data.keys())
hits = data.get("hits", [])
if hits:
    print(hits[0].get("name", "Unknown"))
else:
    print("No results")
```

**Steps / notes:** KeyError missing key; IndexError empty or too short list; check structure before indexing.

**Verify / expected:** No results.

## 17 Validate files and troubleshoot parsing

**EXTENDED**

```bash
python3 -m json.tool myfile.json
python3 -c "import yaml; print(yaml.safe_load(open("myfile.yaml")))"
```

**Steps / notes:** JSON invalid quotes/trailing comma -> JSONDecodeError. YAML requires spaces not tabs for indentation. XML malformed/unclosed tags -> ParseError. Missing XML element often means namespace or path mismatch. Avoid displaying actual tokens in screenshots.

**Verify / expected:** Successful parse prints structured data.

## 18 Create small JSON practice fixture

**EXTENDED**

```python
import json
data = {"access_token": "DEMO_TOKEN", "expires_in": 1209600, "refresh_token": "DEMO_REFRESH", "refreshtokenexpires_in": 7776000}
with open("practice.json", "w") as f:
    json.dump(data, f, indent=4)
```

**Steps / notes:** Use fixture only if practicing without lab files; do not overwrite supplied originals.

**Verify / expected:** python3 -m json.tool practice.json

## 19 Create small YAML practice fixture

**EXTENDED**

```python
import yaml
data = {"access_token": "DEMO_TOKEN", "expires_in": 1209600}
with open("practice.yaml", "w") as f:
    yaml.safe_dump(data, f, explicit_start=True)
```

**Steps / notes:** YAML object equivalent to Python dict.

**Verify / expected:** cat practice.yaml

## 20 Extract only selected JSON keys

**EXTENDED**

```python
import json
with open("myfile.json") as f:
    data = json.load(f)
selected = {k: data[k] for k in ("expires_in", "refreshtokenexpires_in") if k in data}
print(json.dumps(selected, indent=2))
```

**Steps / notes:** Select keys safely and omit tokens for sharing.

**Verify / expected:** JSON with expiration fields.

## 21 Parse XML namespaced config element attributes

**EXTENDED**

```python
import xml.etree.ElementTree as ET
root = ET.parse("myfile.xml").getroot()
ns = {"nc": "urn:ietf:params:xml:ns:netconf:base:1.0", "t": "http://netconfcentral.org/ns/test"}
el = root.find("nc:edit-config/nc:config/t:int8.1", ns)
if el is not None:
    print(el.text)
    print(el.get("{" + ns["nc"] + "}operation"))
```

**Steps / notes:** Lab XML has second namespace for int8.1 and qualified nc:operation attribute.

**Verify / expected:** 9 and create.

## 22 Print XML tree tags to diagnose namespace

**EXTENDED**

```python
import xml.etree.ElementTree as ET
root = ET.parse("myfile.xml").getroot()
for e in root.iter():
    print(e.tag, e.attrib, (e.text or "").strip())
```

**Steps / notes:** Inspect full namespace-qualified tag and attributes before writing find path.

**Verify / expected:** All element tags printed.

## 23 Handle JSON or file errors

**EXTENDED**

```python
import json
try:
    with open("myfile.json") as f:
        data = json.load(f)
    print(data.get("expires_in", "Missing"))
except FileNotFoundError:
    print("Check file path")
except json.JSONDecodeError:
    print("Invalid JSON")
```

**Steps / notes:** Separate missing file from malformed data.

**Verify / expected:** Readable error or value.

## 24 Compare file formats side by side

**EXTENDED**

**Steps / notes:** JSON: {"name": "R1", "enabled": true}. YAML: name: R1 on first line, enabled: true on second (same indentation). XML: <device><name>R1</name><enabled>true</enabled></device>. JSON/YAML map into dict/list/scalars; ElementTree XML gives element objects and text strings that need explicit conversion.

**Verify / expected:** Same logical name and enabled state, different representation.

## 25 Extract list of records from YAML and write filtered JSON

**EXTENDED**

```python
import json
import yaml
raw = "devices:\n  - name: R1\n    enabled: true\n  - name: S1\n    enabled: false\n"
data = yaml.safe_load(raw)
active = [d for d in data["devices"] if d["enabled"]]
print(json.dumps(active, indent=2))
```

**Steps / notes:** safe_load accepts string as well as open file. Filter Boolean fields rather than string "true".

**Verify / expected:** Only R1 returned.
