Part - 01

##Day 10 Notes – Creating Elements with JavaScript

createElement
const li = document.createElement("li");
Creates a new HTML element.
textContent
li.textContent = "Python";
Adds text inside the element.
appendChild
skillList.appendChild(li);
Adds the new element to the page.
innerHTML = ""
skillList.innerHTML = "";
Clears all old content inside an element.
Full Pattern
const list = document.querySelector("#skills ul");
list.innerHTML = "";

for (let skill of skills) {
const li = document.createElement("li");
li.textContent = skill;
list.appendChild(li);
}
Key Point:
JavaScript can create new HTML elements and add them to the page dynamically.


Example;
script.js:
```
// Skills Array
const skills = ["Python", "SQL", "HTML", "CSS", "JavaScript", "Git", "Networking"];

// Show Skills on Page
const skillList = document.querySelector("#skills ul");
skillList.innerHTML = ""; // Clear old items

for (let skill of skills) {
  const li = document.createElement("li");
  li.textContent = skill;
  skillList.appendChild(li);
}

// Projects Array
const projects = [
  {
    title: "Portfolio Website",
    tech: "HTML, CSS, JavaScript"
  },
  {
    title: "Todo App",
    tech: "JavaScript"
  }
];

// Show Projects on Page
const projectList = document.querySelector("#projects ul");
projectList.innerHTML = ""; // Clear old items

for (let project of projects) {
  const li = document.createElement("li");
  li.textContent = `${project.title} (${project.tech})`;
  projectList.appendChild(li);
}
```

Part - 02

# Day 10 — Burp Repeater Quick Notes

## Repeater

Used to **manually edit and resend individual HTTP requests**.

```text
Proxy → Capture → Send to Repeater
                 ↓
              Modify
                 ↓
               Send
                 ↓
             Compare
```

## Parameter

A value sent to the server to tell it what to process.

Example:

```http
GET /product?id=42
```

```text
id = parameter
42 = value
```

Parameters can appear in:

* URL/query
* POST body
* JSON
* Cookies
* Headers

## Response Testing

After changing an input, compare:

* Status code
* Response length
* Response body
* Headers
* Error messages

## Testing Rule

**Change one thing at a time** → easier to identify what caused the response change.

## Proxy vs Repeater

```text
Proxy    → intercepts live browser traffic
Repeater → manually edits/resends copied requests
```

## Core Pentesting Workflow

```text
Capture → Understand → Modify ONE input → Send → Compare → Assess
```

**Safety:** Only test your own applications or authorized labs.
