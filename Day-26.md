Part - 01

Day 5 Notes – Authentication

1.Core Difference:
-Authentication → Proving who you are
-Authorization → What you are allowed to do

2.Common Methods:
-Session + Cookie → Server remembers the user
-JWT (JSON Web Token) → Client stores a signed token and sends it with requests

3.Basic Login Flow:
User enters email + password
→ Frontend sends it to Backend
→ Backend checks database
→ If correct, Backend creates Session or JWT
→ Frontend stores it and uses it for future requests

4.Essential Terms:
-Token → Digital pass given after login
-Cookie → Small data stored in the browser
-Hashing → Converting password into unreadable form
-Session → Server-side memory of the logged-in user

5.Security Rules:
-Never store passwords in plain text (always hash them)
-Use HTTPS
-Give tokens an expiration time
-Prefer httpOnly cookies when possible
-Protect sensitive routes with authentication check

Part - 02

DAY 26 — WEB MINI-PENTEST

OBJECTIVE:
Perform an end-to-end web pentest on an authorized lab.

WORKFLOW:
Nmap → Web Mapping → Burp → Vulnerability Testing → Evidence

RECON:
nmap -sC -sV <TARGET>

Record:
IP
Open ports
Services/versions
Web endpoints

BURP:
Proxy → HTTP History → Repeater

Inspect:
Method
Path
Parameters
Cookies
Headers
Response

TESTING:
Baseline request → Change ONE thing → Compare response → Confirm behavior

FOCUS:
IDOR / Broken Access Control
SQL Injection
XSS
CSRF
File Upload
Path Traversal

EVIDENCE:
Finding
Endpoint/parameter
Normal vs changed behavior
Status/response
Impact
Screenshot

KEY RULE:
Map first → Test carefully → Confirm → Document.
