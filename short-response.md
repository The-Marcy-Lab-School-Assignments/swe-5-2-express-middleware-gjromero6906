# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
Express “wraps” `node:http` by building on top of Node’s core HTTP module and providing higher-level abstractions for handling requests and responses. If I were handling a `GET /api/users` request using `node:http`, I would need to manually check `req.method`, inspect `req.url`, parse the URL, set response headers, and send back JSON using `res.writeHead()` and `res.end()`. In Express, I can simply write `app.get('/api/users', (req, res) => { ... })`, and Express automatically handles routing, parsing the URL, setting status codes, and sending JSON with `res.json()`. Express also simplifies serving static files and middleware setup, which required much more manual logic when using `node:http`.

---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:
In Express, _middleware_ are functions that run during the request-response cycle before the final response is sent. They can modify the `req` or `res` object, perform logging, authentication, or validation, and then call `next()` to pass control to the next middleware or controller. Controllers are responsible for handling the core business logic of an endpoint and sending the final response back to the client. Middleware and controllers work together in sequence: middleware processes or filters the request first, and once everything is validated or prepared, the controller generates and sends the response

---

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
Query strings and route parameters are similar because they both pass data from the client to the server as part of the URL. However, route parameters are part of the URL path itself (for example, `/api/users/:id`) and are typically used to identify a specific resource, such as a user by ID. Query strings come after a `?` in the URL (for example, `/api/users?role=admin`) and are usually used for filtering, sorting, or optional data. I would use route parameters when retrieving a specific user by ID, and query strings when filtering users by role or status.

---

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
When we fetch from a relative path like `/api/quotes`, the browser automatically sends the request to the same origin (same protocol, domain, and port) that served the frontend. When we fetch from a full URL like `https://dog.ceo/api/breeds/image/random`, we are making a cross-origin request to a completely different server. We do not usually send a fetch request like `http://localhost:8080/api/quotes` because if the frontend is already being served from `localhost:8080`, a relative path is cleaner and avoids hardcoding the domain and port. Using relative paths also makes the application easier to deploy, since the origin may change in production.
