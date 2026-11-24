[Back to main index](README.md)

# Integrate REST APIs with Python

**Source:** Lab 4.9.2, pp. 1–25

GraphHopper examples follow the lab endpoints and vehicle parameter. External service contracts may differ from the 2024 lab: check the instructor-provided API docs if rejected (some versions use profile). Do not commit real keys; use getpass or environment variable. Network calls not live-tested here.

## Task index

- [01 Prepare project and API key](#01-prepare-project-and-api-key)
- [02 Build query URL with urlencode](#02-build-query-url-with-urlencode)
- [03 GET JSON and inspect status](#03-get-json-and-inspect-status)
- [04 Geocoding function — lab tuple pattern](#04-geocoding-function--lab-tuple-pattern)
- [05 Call geocoding function twice](#05-call-geocoding-function-twice)
- [06 Build route URL with repeated point parameters](#06-build-route-url-with-repeated-point-parameters)
- [07 Parse route distance time and instructions](#07-parse-route-distance-time-and-instructions)
- [08 Complete GraphHopper directions app](#08-complete-graphhopper-directions-app)
- [09 Generic authenticated API request template](#09-generic-authenticated-api-request-template)
- [10 Test route parsing offline with mock response](#10-test-route-parsing-offline-with-mock-response)
- [11 Read API key from environment securely](#11-read-api-key-from-environment-securely)
- [12 Extract geocoding location type and optional fields](#12-extract-geocoding-location-type-and-optional-fields)
- [13 Encode repeated points with doseq](#13-encode-repeated-points-with-doseq)
- [14 Format duration and round values independently](#14-format-duration-and-round-values-independently)
- [15 Handle API status and empty results safely](#15-handle-api-status-and-empty-results-safely)
- [16 Retry an empty location input without losing quit command](#16-retry-an-empty-location-input-without-losing-quit-command)
- [17 Display server error message without printing key](#17-display-server-error-message-without-printing-key)
- [18 Loop instructions using index as in lab](#18-loop-instructions-using-index-as-in-lab)

## 01 Prepare project and API key

**LAB**

```bash
mkdir -p ~/labs/devnet-src/graphhopper
cd ~/labs/devnet-src/graphhopper
python3 -c "import requests"
```

**Steps / notes:** Create GraphHopper account and API key using course instructions; save locally, not GitHub. Open folder in VS Code. Lab incrementally saves graphhopper_parse-json_1.py etc.

**Verify / expected:** Import succeeds.

## 02 Build query URL with urlencode

**LAB**

```python
import urllib.parse
from getpass import getpass
key = getpass("API key: ")
base = "https://graphhopper.com/api/1/geocode?"
url = base + urllib.parse.urlencode({"q": "Washington, D.C.", "limit": 1, "key": key})
print(url.replace(key, "REDACTED"))
```

**Steps / notes:** urlencode handles special characters (space +, comma %2C). Never print real key in shared output.

**Verify / expected:** URL includes q=Washington%2C+D.C.&limit=1.

## 03 GET JSON and inspect status

**LAB + EXTENDED**

```python
import requests
from getpass import getpass
r = requests.get("https://graphhopper.com/api/1/geocode", params={"q": "Singapore", "limit": 1, "key": getpass("API key: ")}, timeout=15)
print(r.status_code)
r.raise_for_status()
data = r.json()
print(data)
```

**Steps / notes:** status_code integer; text raw string; json() parsed object; headers response headers.

**Verify / expected:** 200 and hits list if successful.

## 04 Geocoding function — lab tuple pattern

**LAB**

```python
import requests
import urllib.parse

def geocoding(location, key):
    base = "https://graphhopper.com/api/1/geocode?"
    url = base + urllib.parse.urlencode({"q": location, "limit": 1, "key": key})
    replydata = requests.get(url, timeout=15)
    status = replydata.status_code
    if status != 200:
        return status, None, None, location
    hits = replydata.json().get("hits", [])
    if not hits:
        return status, None, None, location
    hit = hits[0]
    lat = hit["point"]["lat"]
    lng = hit["point"]["lng"]
    new_loc = ", ".join(hit[k] for k in ("name", "state", "country") if hit.get(k))
    return status, lat, lng, new_loc

```

**Steps / notes:** Adapted from lab Parts 4 steps 7–9. Returns 4-item tuple (status, lat, lng, location). Uses None instead of lab string "null" and checks empty hits.

**Verify / expected:** With valid location and key, tuple begins 200 with coordinates.

## 05 Call geocoding function twice

**LAB**

```python
from getpass import getpass
# Place below the geocoding function in previous use case
key = getpass("API key: ")
orig = geocoding("Washington, D.C.", key)
dest = geocoding("Baltimore, Maryland", key)
print(orig, dest)
status, lat, lng, name = orig
```

**Steps / notes:** orig[0] status, [1] latitude, [2] longitude, [3] display name. Tuple unpacking equivalent.

**Verify / expected:** Two tuples; actual coordinates vary.

## 06 Build route URL with repeated point parameters

**LAB**

```python
import urllib.parse
# orig, dest, key from geocoding example
if orig[1] is not None and dest[1] is not None:
    params = [("key", key), ("vehicle", "car"),
              ("point", f"{orig[1]},{orig[2]}"),
              ("point", f"{dest[1]},{dest[2]}")]
    url = "https://graphhopper.com/api/1/route?" + urllib.parse.urlencode(params)
    print(url.replace(key, "REDACTED"))
```

**Steps / notes:** Repeated keys require list of tuples or doseq=True with list value. Point order is latitude,longitude. Do not use duplicate dictionary keys; last wins.

**Verify / expected:** URL contains two point= parameters.

## 07 Parse route distance time and instructions

**LAB**

```python
# data = response.json() after successful routing response
path = data["paths"][0]
km = path["distance"] / 1000
miles = km / 1.609344
seconds = int(path["time"] / 1000)
hours, rem = divmod(seconds, 3600)
minutes, seconds = divmod(rem, 60)
print(f"Distance: {km:.1f} km / {miles:.1f} miles")
print(f"Duration: {hours:02d}:{minutes:02d}:{seconds:02d}")
for step in path.get("instructions", []):
    print(f"{step['text']} ({step['distance']/1000:.1f} km)")
```

**Steps / notes:** distance meters; time milliseconds; divmod splits quotient and remainder. Iterate instructions list; no hard-coded number of turns.

**Verify / expected:** Example 62100 m -> 62.1 km; 3089000 ms -> 00:51:29.

## 08 Complete GraphHopper directions app

**LAB**

```python
import requests
import urllib.parse
from getpass import getpass

BASE = "https://graphhopper.com/api/1/"
key = getpass("GraphHopper API key: ")

def geocoding(location, key):
    url = BASE + "geocode?" + urllib.parse.urlencode(
        {"q": location, "limit": 1, "key": key})
    r = requests.get(url, timeout=15)
    if r.status_code != 200:
        print("Geocoding HTTP status:", r.status_code)
        return r.status_code, None, None, location
    hits = r.json().get("hits", [])
    if not hits:
        print("No matching location")
        return 200, None, None, location
    hit = hits[0]
    name = ", ".join(hit[k] for k in ("name", "state", "country") if hit.get(k))
    return 200, hit["point"]["lat"], hit["point"]["lng"], name

def route(orig, dest, vehicle, key):
    params = [("key", key), ("vehicle", vehicle),
              ("point", f"{orig[1]},{orig[2]}"),
              ("point", f"{dest[1]},{dest[2]}")]
    r = requests.get(BASE + "route", params=params, timeout=20)
    print("Routing API Status:", r.status_code)
    if r.status_code != 200:
        print("Routing failed; inspect API docs and input")
        return
    paths = r.json().get("paths", [])
    if not paths:
        print("No route found")
        return
    path = paths[0]
    km = path["distance"] / 1000
    h, rem = divmod(int(path["time"] / 1000), 3600)
    m, s = divmod(rem, 60)
    print(f"Directions from {orig[3]} to {dest[3]} by {vehicle}")
    print(f"Distance: {km:.1f} km / {km/1.609344:.1f} miles")
    print(f"Trip Duration: {h:02d}:{m:02d}:{s:02d}")
    for step in path.get("instructions", []):
        d = step["distance"] / 1000
        print(f"{step['text']} ({d:.1f} km / {d/1.609344:.1f} miles)")

while True:
    vehicle = input("car, bike, foot (q to quit): ").strip().lower()
    if vehicle in ("q", "quit"):
        break
    if vehicle not in ("car", "bike", "foot"):
        print("Invalid profile; using car")
        vehicle = "car"
    start = input("Starting location: ").strip()
    if start.lower() in ("q", "quit"):
        break
    end = input("Destination: ").strip()
    if end.lower() in ("q", "quit"):
        break
    if not start or not end:
        print("Enter both locations")
        continue
    try:
        orig = geocoding(start, key)
        dest = geocoding(end, key)
        if orig[1] is None or dest[1] is None:
            continue
        route(orig, dest, vehicle, key)
    except requests.RequestException:
        print("Network or HTTP request failed")
    except (ValueError, KeyError, IndexError, TypeError):
        print("Unexpected API response format")
```

**Steps / notes:** Save as graphhopper.py. Run python3 graphhopper.py. Uses lab vehicle parameter and tuple pattern; adds timeout/empty checks and does not print keys. If API docs specify profile, change the single parameter name and permitted profiles accordingly.

**Verify / expected:** Test nearby cities with car/bike/foot, invalid input, empty locations, and q. Distances and directions depend on live API.

## 09 Generic authenticated API request template

**EXTENDED**

```python
import requests
from getpass import getpass
url = "http://library.demo.local/api/v1/books"
headers = {"X-API-KEY": getpass("Token: "), "Accept": "application/json"}
try:
    r = requests.get(url, headers=headers, timeout=10)
    r.raise_for_status()
    if r.status_code != 204:
        print(r.json())
except requests.Timeout:
    print("Timed out")
except requests.HTTPError as exc:
    print("HTTP error", exc.response.status_code)
except requests.RequestException:
    print("Connection failed")
except ValueError:
    print("Response is not JSON")
```

**Steps / notes:** Adapt method, headers, params, json body as documented. Some APIs use Authorization: Bearer TOKEN instead of X-API-KEY; do not swap unless documented.

**Verify / expected:** Successful response printed, or readable error.

## 10 Test route parsing offline with mock response

**EXTENDED**

```python
data = {"paths": [{"distance": 62100, "time": 3089000,
                    "instructions": [{"text": "Arrive", "distance": 0}]}]}
p = data["paths"][0]
print(f"{p['distance']/1000:.1f} km")
print(p["time"] // 1000)
for i in p["instructions"]:
    print(i["text"])
```

**Steps / notes:** Use mock response to test parsing without network. Does not prove actual API request works.

**Verify / expected:** 62.1 km; 3089; Arrive.

## 11 Read API key from environment securely

**EXTENDED**

```python
import os
from getpass import getpass
key = os.environ.get("GRAPHHOPPER_API_KEY") or getpass("API key: ")
```

**Steps / notes:** Avoid hardcoding secrets. In Bash, read -rs GRAPHHOPPER_API_KEY; export GRAPHHOPPER_API_KEY (then unset when done).

**Verify / expected:** Key available without printing it.

## 12 Extract geocoding location type and optional fields

**LAB**

```python
hit = {"name": "Singapore", "country": "Singapore", "osm_value": "city"}
print(hit.get("osm_value", "unknown"))
print(", ".join(hit[k] for k in ("name", "state", "country") if hit.get(k)))
```

**Steps / notes:** Lab shows osm_value, optional state/country; missing keys must not crash.

**Verify / expected:** city; Singapore, Singapore.

## 13 Encode repeated points with doseq

**EXTENDED**

```python
from urllib.parse import urlencode
params = {"vehicle": "car", "point": ["1.3,103.8", "1.4,103.9"]}
print(urlencode(params, doseq=True))
```

**Steps / notes:** Alternative to list of tuples. Add actual key only to real request.

**Verify / expected:** vehicle=car&point=1.3%2C103.8&point=1.4%2C103.9

## 14 Format duration and round values independently

**LAB**

```python
ms = 3089000
hours, remainder = divmod(ms // 1000, 3600)
minutes, seconds = divmod(remainder, 60)
print(f"{hours:02d}:{minutes:02d}:{seconds:02d}")
print(f"{62100/1000:.1f}")
```

**Steps / notes:** Use integer division for whole seconds. .1f displays one decimal place.

**Verify / expected:** 00:51:29; 62.1

## 15 Handle API status and empty results safely

**LAB + EXTENDED**

```python
data = {"hits": []}
status = 200
if status != 200:
    print("API request failed", status)
elif not data.get("hits"):
    print("No location found")
else:
    print(data["hits"][0]["point"])
```

**Steps / notes:** Status 200 does not guarantee results; check list before [0].

**Verify / expected:** No location found.

## 16 Retry an empty location input without losing quit command

**LAB**

```python
def get_location(prompt):
    while True:
        location = input(prompt).strip()
        if location:
            return location
        print("Enter location again")

loc = get_location("Starting Location: ")
if loc.lower() not in ("q", "quit"):
    print(loc)
```

**Steps / notes:** Call for both locations; caller checks q/quit before sending request.

**Verify / expected:** Blank repeats; nonblank accepted.

## 17 Display server error message without printing key

**LAB + EXTENDED**

```python
def error_message(response):
    try:
        msg = response.json().get("message", "No error message")
    except (ValueError, AttributeError):
        msg = "Response was not a JSON object"
    return f"HTTP {response.status_code}: {msg}"

# After API call, if response.status_code != 200:
# print(error_message(response))
```

**Steps / notes:** Lab shows GraphHopper invalid key 401 and routing error 400. Server error may include sensitive URL; review/redact before sharing.

**Verify / expected:** HTTP status and server message.

## 18 Loop instructions using index as in lab

**LAB**

```python
paths_data = {"paths": [{"instructions": [{"text": "Arrive", "distance": 0}]}]}
for each in range(len(paths_data["paths"][0]["instructions"])):
    path = paths_data["paths"][0]["instructions"][each]["text"]
    distance = paths_data["paths"][0]["instructions"][each]["distance"]
    print("{0} ({1:.1f} km / {2:.1f} miles)".format(path, distance/1000, distance/1000/1.61))
```

**Steps / notes:** Direct iteration is shorter, but this is the lab range(len(...)) pattern and uses lab conversion 1.61.

**Verify / expected:** Arrive (0.0 km / 0.0 miles).
