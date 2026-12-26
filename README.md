**TEAM AVAILABILITY TRACKER**

A responsive web-based application that helps teams view and manage the availability of their members. Users can easily check each member's status and update availability with instant feedback.

**SCREENSHOTS**

**Desktop View**

![Desktop Screenshot](screenshot.png)

**Mobile View**

![Mobile Screenshot](Mobile-Screenshot.png)

**TECHNOLOGIES USED**

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript (Fetch API)

**HOW TO RUN THE PROJECT**

Requirements: Python 3.10 or newer.

**Windows**

```bash
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

**macOS / Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open in your browser:

`http://127.0.0.1:5000`

**API ENDPOINTS**

| Method | Path | Description |
|---|---|---|
| GET | `/members` | Get all team members |
| PATCH | `/members/<id>` | Update member availability |

Example request:

```json
{
  "available": true
}
```

**TESTING**

- Tested GET and PATCH API endpoints.
- Verified availability updates.
- Tested invalid request data.
- Tested unknown member IDs.
- Verified SQLite database persistence.
- Tested failure handling using `FAIL_PATCH=1`.
- Checked the mobile layout.

**Test Results: 13 Passed, 0 Failed**

**PROJECT STRUCTURE**

```text
app.py
members.json
requirements.txt
static/
    index.html
    app.js
    style.css
Screenshot.png
Mobile-Screenshot.png
```

**WHAT I LEARNED**

- Building web applications using Flask.
- Creating REST API endpoints.
- Working with SQLite databases.
- Connecting frontend and backend using JavaScript Fetch API.
- Handling API errors.
- Testing responsive layouts.

**CREDITS**

Developed as part of the VirtualWorks Full Stack Development Internship – Task 5.

No external images or icons were used.
