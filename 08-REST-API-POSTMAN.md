[Back to main index](README.md)

# REST API simulator, curl and Postman

**Source:** Uploaded Lab 4.5.5 (internal heading 4.4.5), pp. 1–17; Sample Lab Test, section 3

Base URL: http://library.demo.local/api/v1. Documentation: http://library.demo.local/api/v1/docs. Use only your authorized local simulator. The lab documents GET, POST and DELETE; PUT/PATCH are general API methods, not confirmed simulator endpoints.

## Task index

- [01 Open API documentation and try GET](#01-open-api-documentation-and-try-get)
- [02 List books with curl](#02-list-books-with-curl)
- [03 Get book by ID](#03-get-book-by-id)
- [04 Filter sort and paginate books](#04-filter-sort-and-paginate-books)
- [05 Get token in Swagger UI](#05-get-token-in-swagger-ui)
- [06 Get token in curl without putting password in command](#06-get-token-in-curl-without-putting-password-in-command)
- [07 Store token temporarily in Bash](#07-store-token-temporarily-in-bash)
- [08 Add book using curl](#08-add-book-using-curl)
- [09 Add book in Swagger UI](#09-add-book-in-swagger-ui)
- [10 Delete book by ID using curl](#10-delete-book-by-id-using-curl)
- [11 Delete book in Swagger UI](#11-delete-book-in-swagger-ui)
- [12 Postman GET all books](#12-postman-get-all-books)
- [13 Postman GET specific book or query parameters](#13-postman-get-specific-book-or-query-parameters)
- [14 Postman Basic Auth login](#14-postman-basic-auth-login)
- [15 Postman POST book with API key](#15-postman-post-book-with-api-key)
- [16 Postman DELETE protected book](#16-postman-delete-protected-book)
- [17 Postman save response and reuse requests](#17-postman-save-response-and-reuse-requests)
- [18 HTTP methods and status codes](#18-http-methods-and-status-codes)
- [19 Python GET simulator books](#19-python-get-simulator-books)
- [20 Python login and add one book](#20-python-login-and-add-one-book)
- [21 Complete add 100 random books script](#21-complete-add-100-random-books-script)
- [22 Python delete by ID](#22-python-delete-by-id)
- [23 Use simulator default login for local lab only](#23-use-simulator-default-login-for-local-lab-only)
- [24 Use Postman headers directly](#24-use-postman-headers-directly)
- [25 Inspect request and response in curl](#25-inspect-request-and-response-in-curl)
- [26 Use data=json.dumps as in original lab](#26-use-datajsondumps-as-in-original-lab)
- [27 Faker generate data without API writes](#27-faker-generate-data-without-api-writes)
- [28 Save API response to JSON file](#28-save-api-response-to-json-file)
- [29 Read all book pages using Python](#29-read-all-book-pages-using-python)
- [30 Filter books by author in Python](#30-filter-books-by-author-in-python)
- [31 Import Swagger curl into Postman](#31-import-swagger-curl-into-postman)

## 01 Open API documentation and try GET

**LAB**

**Steps / notes:** Open Chromium > library.demo.local > Click here for API docs > expand /api/v1 > GET /books > Try it out > Execute. Read Request URL, curl, status code, response body and headers. Locks denote protected endpoints.

**Verify / expected:** 200 and JSON list of books.

## 02 List books with curl

**LAB**

```bash
curl -X GET "http://library.demo.local/api/v1/books" -H "accept: application/json"
```

**Steps / notes:** GET reads resources; accept specifies desired response type.

**Verify / expected:** JSON array of book objects.

## 03 Get book by ID

**LAB**

```bash
curl -i "http://library.demo.local/api/v1/books/4"
```

**Steps / notes:** Path parameter is part of URL; replace 4 with existing ID. -i includes response headers.

**Verify / expected:** 200 and a single object if found; otherwise check status/body.

## 04 Filter sort and paginate books

**LAB**

```bash
curl "http://library.demo.local/api/v1/books?includeISBN=true&sortBy=author&page=1"
curl -G "http://library.demo.local/api/v1/books" --data-urlencode "author=Cisco Systems Inc."
```

**Steps / notes:** Available lab query parameters: includeISBN (default false), sortBy (default id), author, page. Quote URLs with &. -G sends encoded query parameters.

**Verify / expected:** ISBN included; sorted by author or filtered to author.

## 05 Get token in Swagger UI

**LAB**

**Steps / notes:** Expand POST /loginViaBasic > Try it out > Execute. Browser prompts for Basic Auth. Use the simulator lab account (username cisco; default password Cisco123! (local simulator only; use assigned value if changed)). Copy entire token value, including prefix before |. Click green Authorize at top > paste token into X-API-KEY value > Authorize > Close.

**Verify / expected:** 200 login response with token; protected operations unlocked.

## 06 Get token in curl without putting password in command

**LAB**

```bash
curl -X POST -u cisco "http://library.demo.local/api/v1/loginViaBasic"
```

**Steps / notes:** curl prompts for password. Copy only token string from JSON, not quotes. Use only simulator credentials.

**Verify / expected:** {"token":"YOUR_TOKEN"}

## 07 Store token temporarily in Bash

**EXTENDED**

```bash
read -r -s -p "API token: " TOKEN; echo
# Use "$TOKEN" in subsequent curl commands
```

**Steps / notes:** Paste token, press Enter. Variable is local shell; not written into command history. unset TOKEN when done.

## 08 Add book using curl

**LAB**

```bash
curl -i -X POST "http://library.demo.local/api/v1/books" \
  -H "X-API-KEY: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"id":4,"title":"IPv6 Fundamentals","author":"Rick Graziani"}'
```

**Steps / notes:** Use a free ID and task values. ISBN optional in lab. Backslash must be last character on line.

**Verify / expected:** 200 in lab; verify GET /books/4.

## 09 Add book in Swagger UI

**LAB**

**Steps / notes:** After Authorize, expand POST /books > Try it out > enter JSON object with id (number), title and author (strings), optional isbn > Execute. Verify body and status, then GET /books/{id}.

**Verify / expected:** 200 and new book.

## 10 Delete book by ID using curl

**LAB**

```bash
curl -i -X DELETE "http://library.demo.local/api/v1/books/4" -H "X-API-KEY: $TOKEN"
```

**Steps / notes:** Delete only the requested ID. Check GET first.

**Verify / expected:** 200 and deleted book; subsequent GET should no longer find it.

## 11 Delete book in Swagger UI

**LAB**

**Steps / notes:** Authorize first. Expand DELETE /books{id} > Try it out > enter requested id > Execute. Re-run GET /books or GET /books/{id}.

**Verify / expected:** Deleted record no longer returned.

## 12 Postman GET all books

**LAB**

**Steps / notes:** Open Postman > + new request > select GET > URL http://library.demo.local/api/v1/books > Send. Response Body > Pretty > JSON; check status. No account needed in supplied VM lab.

**Verify / expected:** 200 OK and book list.

## 13 Postman GET specific book or query parameters

**LAB**

**Steps / notes:** For ID: GET http://library.demo.local/api/v1/books/4. For filtering: GET /books > Params tab > add includeISBN=true, sortBy=author, page=1 or author as requested. Leave unused keys unchecked. Send.

**Verify / expected:** URL gains encoded query string; JSON filtered/sorted.

## 14 Postman Basic Auth login

**LAB**

**Steps / notes:** New request > POST http://library.demo.local/api/v1/loginViaBasic > Authorization > Type Basic Auth > username cisco and simulator default password Cisco123! (local simulator only; use assigned value if changed) > Send. Copy the returned token value.

**Verify / expected:** 200 and token field. Do not confuse Basic Auth with subsequent API Key auth.

## 15 Postman POST book with API key

**LAB**

```json
{"id":4,"title":"IPv6 Fundamentals","author":"Rick Graziani","isbn":"978-1587144778"}
```

**Steps / notes:** New request > POST http://library.demo.local/api/v1/books > Authorization > Type API Key > Key X-API-KEY > Value token > Add to Header. Body > raw > JSON; paste object and Send. Do not duplicate header if Authorization adds it.

**Verify / expected:** 200 OK, GET /books/4 confirms.

## 16 Postman DELETE protected book

**LAB + EXTENDED**

**Steps / notes:** New request > DELETE http://library.demo.local/api/v1/books/4 > Authorization > API Key > X-API-KEY > token > Add to Header > Send. No body needed for this endpoint. Verify by GET.

**Verify / expected:** Book removed.

## 17 Postman save response and reuse requests

**EXTENDED**

**Steps / notes:** Keep GET, login and POST tabs separate. Use Save Response if needed; save requests into a collection if allowed. Optional environment variable: baseUrl=http://library.demo.local/api/v1, then URL {{baseUrl}}/books. Keep real token in local secret variable, not shared collection.

## 18 HTTP methods and status codes

**LAB + EXTENDED**

**Steps / notes:** GET read; POST create/action; PUT replace (if documented); PATCH partial update (if documented); DELETE remove. 200 OK; 201 Created; 204 No Content (do not parse JSON); 400 malformed request; 401 missing/invalid auth; 403 insufficient permission; 404 not found; 405 wrong method; 409 conflict; 429 rate limit; 500 server error. Lab uses 200 for successful POST/DELETE. Use documented endpoint, not invented paths.

## 19 Python GET simulator books

**EXTENDED**

```python
import requests
base = "http://library.demo.local/api/v1"
r = requests.get(base + "/books", params={"includeISBN": "true", "sortBy": "author"}, timeout=10)
r.raise_for_status()
for book in r.json():
    print(book["id"], book["title"], book.get("isbn", "N/A"))
```

**Steps / notes:** params encodes query string; r.json parses body.

**Verify / expected:** Book rows.

## 20 Python login and add one book

**LAB + EXTENDED**

```python
import requests
from getpass import getpass
base = "http://library.demo.local/api/v1"
r = requests.post(base + "/loginViaBasic", auth=("cisco", getpass("Lab password: ")), timeout=10)
r.raise_for_status()
token = r.json()["token"]
book = {"id": 4, "title": "IPv6 Fundamentals", "author": "Rick Graziani"}
r = requests.post(base + "/books", headers={"X-API-KEY": token}, json=book, timeout=10)
print(r.status_code, r.text)
r.raise_for_status()
```

**Steps / notes:** Use a free ID. json= sets JSON content type automatically; lab uses data=json.dumps(book) plus explicit header.

**Verify / expected:** 200 and book response.

## 21 Complete add 100 random books script

**LAB**

```python
import requests
from faker import Faker
from getpass import getpass

APIHOST = "http://library.demo.local"
LOGIN = "cisco"
PASSWORD = getpass("Simulator password: ")

def getAuthToken():
    r = requests.post(f"{APIHOST}/api/v1/loginViaBasic",
                      auth=(LOGIN, PASSWORD), timeout=10)
    r.raise_for_status()
    return r.json()["token"]

def addBook(book, apiKey):
    r = requests.post(f"{APIHOST}/api/v1/books",
                      headers={"X-API-KEY": apiKey},
                      json=book, timeout=10)
    r.raise_for_status()
    print(f"Book {book['id']} added")

apiKey = getAuthToken()
fake = Faker()
start = 4  # choose first unused ID range
for i in range(start, start + 100):
    book = {"id": i, "title": fake.catch_phrase(),
            "author": fake.name(), "isbn": fake.isbn13()}
    addBook(book, apiKey)
```

**Steps / notes:** Lab directory ~/labs/devnet-src/school-library; original script add100RandomBooks.py. Install Faker if missing. range(4,104) = exactly 100 IDs 4–103, not 101; use 6–105 if preserving IDs 4,5. Check ALL existing pages before selecting free IDs. Only run bulk writes when asked.

**Verify / expected:** Refresh library website; API docs paginate (page=2 etc).

## 22 Python delete by ID

**EXTENDED**

```python
import requests
from getpass import getpass
base = "http://library.demo.local/api/v1"
token = getpass("API token: ")
book_id = int(input("Book ID to delete: "))
r = requests.delete(f"{base}/books/{book_id}", headers={"X-API-KEY": token}, timeout=10)
print(r.status_code, r.text)
r.raise_for_status()
```

**Steps / notes:** Check requested ID before executing.

**Verify / expected:** Verify GET of that ID no longer returns book.

## 23 Use simulator default login for local lab only

**LAB**

**Steps / notes:** The provided lab specifies username cisco and password Cisco123! for the local School Library simulator. This is a published demonstration credential, not your GitHub/GraphHopper password. If instructor changed it, use the assigned value. Never reuse this password for a real account.

**Verify / expected:** POST /loginViaBasic returns token; do not publish actual token.

## 24 Use Postman headers directly

**EXTENDED**

**Steps / notes:** For protected request choose Authorization > No Auth if manually setting headers. Headers tab: X-API-KEY = current token; Content-Type = application/json for JSON payload; Accept = application/json as needed. Do not add duplicate auth values.

**Verify / expected:** Request sends only intended headers.

## 25 Inspect request and response in curl

**EXTENDED**

```bash
curl -sS -w "\nHTTP %{http_code}\n" "http://library.demo.local/api/v1/books"
```

**Steps / notes:** -s silent progress; -S shows errors; -w prints status after body. Use -i for headers. Avoid -v with credentials when sharing logs.

**Verify / expected:** Body followed by HTTP 200.

## 26 Use data=json.dumps as in original lab

**LAB**

```python
import json
import requests
from getpass import getpass
book = {"id": 4, "title": "Practice", "author": "Example"}
headers = {"Content-type": "application/json", "X-API-Key": getpass("Token: ")}
r = requests.post("http://library.demo.local/api/v1/books", headers=headers, data=json.dumps(book), timeout=10)
print(r.status_code, r.text)
```

**Steps / notes:** Equivalent to json=book if content type correctly set. Check free ID first.

**Verify / expected:** 200 in lab.

## 27 Faker generate data without API writes

**LAB**

```python
from faker import Faker
fake = Faker()
for i in range(3):
    print(fake.catch_phrase(), fake.name(), fake.isbn13())
```

**Steps / notes:** Lab uses these three methods. Random values change each run.

**Verify / expected:** Three fake book records.

## 28 Save API response to JSON file

**EXTENDED**

```python
import json
import requests
r = requests.get("http://library.demo.local/api/v1/books", timeout=10)
r.raise_for_status()
with open("books.json", "w") as f:
    json.dump(r.json(), f, indent=4)
```

**Steps / notes:** Save data, not Response object. Do not save login response with token.

**Verify / expected:** python3 -m json.tool books.json

## 29 Read all book pages using Python

**EXTENDED**

```python
import requests
url = "http://library.demo.local/api/v1/books"
page = 1
seen = set()
while True:
    r = requests.get(url, params={"page": page}, timeout=10)
    r.raise_for_status()
    books = r.json()
    if not books:
        break
    new = [b for b in books if b["id"] not in seen]
    if not new:
        break
    for b in new:
        print(b["id"], b["title"])
        seen.add(b["id"])
    page += 1
```

**Steps / notes:** Lab uses page parameter; this extension assumes array response and empty/repeated page at end. If API returns an out-of-range error instead, follow docs and stop at last page. Do not treat first page as full database.

**Verify / expected:** Prints unique returned IDs across pages.

## 30 Filter books by author in Python

**LAB + EXTENDED**

```python
import requests
url = "http://library.demo.local/api/v1/books"
r = requests.get(url, params={"author": "Cisco Systems Inc.", "includeISBN": "true"}, timeout=10)
r.raise_for_status()
for b in r.json():
    print(b["author"], b["title"], b.get("isbn", "N/A"))
```

**Steps / notes:** requests encodes spaces and punctuation automatically.

**Verify / expected:** Matching author records.

## 31 Import Swagger curl into Postman

**EXTENDED**

**Steps / notes:** Execute desired request in simulator docs, copy curl command, in Postman choose Import > Raw text (or paste as supported by installed version), import. Verify method, URL, Params, Headers and Body before Send. If copied curl contains token, keep local and do not save to shared collection.

**Verify / expected:** Matches original request settings.
