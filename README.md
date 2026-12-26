\# Team Availability Tracker



A simple Team Availability Tracker that helps teams check and update the availability of their members. It is designed for teams who want to manage member availability easily.



\## Screenshots



\### Desktop View

!\[Desktop Screenshot](screenshot.png)



\### Mobile View

!\[Mobile Screenshot](Mobile-Screenshot.png)



\## Built With



\- Python

\- Flask

\- SQLite

\- HTML

\- CSS

\- JavaScript (Fetch API)



\## Run It on Your Computer



\*\*Requirements:\*\* Python 3.10 or newer.



\### Windows



```bash

python -m venv .venv

.venv\\Scripts\\python -m pip install -r requirements.txt

.venv\\Scripts\\python app.py

```



\### macOS / Linux



```bash

python3 -m venv .venv

.venv/bin/python -m pip install -r requirements.txt

.venv/bin/python app.py

```



Open this URL in your browser:



`http://127.0.0.1:5000`



\## API



| Method | Path | Description |

|---|---|---|

| GET | `/members` | Get all team members |

| PATCH | `/members/<id>` | Update a member's availability |



Example request body:



```json

{

&#x20; "available": true

}

```



\## How I Tested It



\- Started the Flask server and checked the application in the browser.

\- Tested GET and PATCH API routes.

\- Tested valid and invalid availability updates.

\- Tested unknown member IDs.

\- Tested database persistence.

\- Tested failure handling using `FAIL\_PATCH=1`.

\- Checked the mobile layout.



\*\*Checker Result:\*\* 13 passed, 0 failed.



\## Project Structure



```text

app.py

members.json

requirements.txt

static/

&#x20;   index.html

&#x20;   app.js

&#x20;   style.css

Screenshot.png

Mobile-Screenshot.png

```



\## What I Learned



\- Building web applications using Flask.

\- Creating REST API endpoints.

\- Working with SQLite databases.

\- Using JavaScript Fetch API to communicate with the backend.

\- Handling API errors and updating the user interface.

\- Testing responsive layouts for mobile devices.



\## Credits



This project was developed as part of the VirtualWorks Full Stack Development Internship Task 5. No external images or icons were used.

