Part - 01

Day 13 Notes – Improved Todo List

Mark as Completed
li.addEventListener("click", function () {
li.classList.toggle("completed");
});
CSS for Completed
.completed {
text-decoration: line-through;
color: gray;
}
Add Task on Enter Key
input.addEventListener("keypress", function (e) {
if (e.key === "Enter") {
addTask();
}
});
stopPropagation()
Used so clicking Delete doesn’t also trigger the complete action.
Better Structure


Made a separate function addTask()
Reused it for both button click and Enter key

Key Point:
We can add multiple interactions on the same element (complete + delete).

code:

todo.js:
```
const input = document.querySelector("#todoInput");
const addBtn = document.querySelector("#addBtn");
const todoList = document.querySelector("#todoList");

// Function to add task
function addTask() {
  const task = input.value.trim();

  if (task === "") {
    alert("Please enter a task");
    return;
  }

  const li = document.createElement("li");
  li.textContent = task;

  // Complete task on click
  li.addEventListener("click", function () {
    li.classList.toggle("completed");
  });

  // Delete button
  const deleteBtn = document.createElement("button");
  deleteBtn.textContent = "Delete";
  deleteBtn.addEventListener("click", function (e) {
    e.stopPropagation(); // Prevent triggering complete
    li.remove();
  });

  li.appendChild(deleteBtn);
  todoList.appendChild(li);
  input.value = "";
}

// Add button click
addBtn.addEventListener("click", addTask);

// Add task on Enter key
input.addEventListener("keypress", function (e) {
  if (e.key === "Enter") {
    addTask();
  }
});
```

todo.css:
```
body {
  font-family: Arial, sans-serif;
  background: #612c2c;
  display: flex;
  justify-content: center;
  padding-top: 100px;
}

.container {
  background: rgb(179, 95, 74);
  padding: 6%;
  border-radius: 8px;
  width: 400px;
  border: none;
  color: white;
}

input {
  width: 100%;
  padding: 8px;
}

button {
  padding: 8px 12px;
  cursor: pointer;
  background: #1853c0;
  border: none;
  color: white;
}

li {
  margin-top: 100px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.completed {
  text-decoration: line-through;
  color: gray;
  opacity: 0.7;
}

li {
  cursor: pointer;
  padding: 8px;
  border-bottom: 1px solid #ddd;
}

li button {
  margin-left: 10px;
}

```

Part - 02

DAY 13 — OWASP TOP 10 FOUNDATIONS

OWASP Top 10 → A list of major web application security risk categories.

1.Broken Access Control
→ Users can access resources/actions they shouldn't.
→ IDOR/BOLA belongs here.

2.Cryptographic Failures
→ Sensitive data is not properly protected.
→ Examples: weak encryption, poor key handling, insecure transmission.

3.Injection
→ Untrusted input changes the meaning of a query, command, or interpreter.
→ Examples: SQL Injection, XSS, OS Command Injection.

4.Insecure Design
→ Security weakness exists in the application's design or logic.

5.Security Misconfiguration
→ Insecure settings, default configurations, unnecessary features, exposed debug/error information, etc.

6.Vulnerable & Outdated Components
→ Using outdated or vulnerable libraries, frameworks, plugins, or dependencies.

7.Identification & Authentication Failures
→ Problems with login, identity verification, or session management.

8.Software & Data Integrity Failures
→ Software or data is trusted without properly verifying its integrity.

9.Security Logging & Monitoring Failures
→ Attacks aren't properly detected, recorded, or investigated.

10.SSRF
→ Server is manipulated into making unintended network requests.

QUICK MEMORY
Access Control → Who can access what?
Cryptography → Is data protected?
Injection → Can input change execution?
Design → Is the security model flawed?
Configuration → Is it configured securely?
Components → Are dependencies safe?
Authentication → Is identity handled securely?
Integrity → Can trusted software/data be tampered with?
Logging → Can attacks be detected?
SSRF → Can the server be tricked into making requests?

ROADMAP
Day 01–13 → Foundations + Web Security Basics ✅

Day 14 → SQL Injection 🔜
Day 15 → XSS
Day 16 → CSRF
Day 17 → File Upload
Day 18 → Path Traversal
Day 19 → Command Injection
Day 20 → SSRF
Day 21 → API Security
...
