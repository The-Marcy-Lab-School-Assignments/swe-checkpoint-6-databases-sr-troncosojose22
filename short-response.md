# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**

**Authentication** is proving who you are, like logging in with your email and password to a website. **Authorization** is proving what you're allowed to do, like that same logged-in user getting a `403 Forbidden` when they try to delete content that is owned by another user. Authentication always comes first; authorization uses the result of it.

---

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

Storing passwords as **plaintext** is bad because if your database is breached, an attacker instantly has every user's credentials, and since people reuse passwords, the damage spreads far beyond your app. **Hashing** solves this by running the password through a one-way function (e.g. bcrypt) that produces a fixed-length string, so you store the hash, never the original. The key properties that make this work are: it's deterministic (same input always produces the same hash), one-way (you can't reverse it to get the original), and collision-resistant (two different inputs shouldn't produce the same hash). To verify a login, the server hashes the submitted password and compares it to the stored hash — if they match, the password is correct, without ever storing or retrieving the plaintext. Good hashing algorithms like bcrypt also incorporate a salt (random data mixed in before hashing) to defeat precomputed rainbow table attacks.

---

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**

**HTTP** being **stateless** means every request is completely independent, the server has no built-in memory of previous requests, so each one arrives with zero context about who sent it or what they've done before. This is a problem for auth because after you log in, the next request you make would be treated as if you're a stranger. Cookies solve this by giving the client a small piece of state to carry on the server's behalf, after a successful login, the server sends back a header containing a session ID, and the browser automatically attaches that cookie to every subsequent request via the Cookie header. The server reads it, validates it, and knows who you are, effectively simulating statefulness on top of a stateless protocol. Without cookies, you'd have to re-authenticate on every single request.

---

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**

Hiding **UI** elements is purely cosmetic, anyone with `curl` can fire a request directly at `DELETE /api/users/:id` without ever touching your frontend. The two layers the backend must enforce are: authentication, and authorization. The frontend is just a convenience layer; the **server** must assume every incoming request is potentially malicious and enforce its own rules independently.

---

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

**SQL injection** is when an attacker supplies input that breaks out of the intended string and executes arbitrary SQL. The code is unsafe because it **interpolates** raw user input directly into the SQL string, letting the input change the structure of the query itself. Parameterized queries fix this by separating the SQL from the data, `pool.query('SELECT _ FROM users WHERE username = $1', [username])` sends the query and the value separately, so the database treats the input as a literal string value no matter what it contains, making it structurally impossible to escape into the query.

---

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**

Because our client-side auth state resets on every page refresh, the frontend loses track of who's logged in, even though our cookie is still valid. The `/api/auth/me` endpoint solves this by giving the frontend a way to refresh on load: the browser sends its cookie, the server validates it and returns the current user's data (id, name, role, etc.), and the frontend populates its auth state from that response. If the cookie is missing or expired, the server returns `401` and the frontend redirects to login.

---
