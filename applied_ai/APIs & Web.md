**Target:** Tech Mahindra — Digital Catalyst (AI Role)  
**Scope Covered:** REST APIs, HTTP Methods, Status Codes, Payloads, Headers/Params, Auth (API Keys, Tokens, JWT, OAuth), and API Tools (`curl`, Swagger, `pytest` + `requests`) *(Postman skipped)*

---

## 1. What is a REST API?
* **Definition:** **Representational State Transfer** — an *architectural style* (not a protocol) for client–server communication over HTTP, typically exchanging JSON.
* **Core Pieces:**
  * **Client:** Initiates the request (React app, mobile app, Postman, or another backend).
  * **Server:** Processes logic/DB/model calls and returns a response.
  * **Request:** HTTP method + URL (resource) + headers + optional body.
  * **Response:** **Status code** + headers + body (usually JSON).
* **Key Principles:**
  * **Resource-based URLs:** Use **nouns**, not verbs (`GET /users`, `POST /users` — never `GET /fetchAllUsers`). Resources are identified by a URL/URI.
  * **Stateless:** Every request carries all context/auth needed; the server keeps no client session in memory.
  * **Why Statelessness Helps Scaling:** Any server instance behind a **load balancer** can handle any request seamlessly → easy **horizontal scaling** and zero session loss if an instance crashes.
* **AI / RAG Tie-In:** In a RAG app, React is the **client** calling your FastAPI backend (**server**); your FastAPI backend then acts as a **client** when calling the Gemini/LLM REST API (**server**).

---

## 2. HTTP Methods (GET, POST, PUT, PATCH, DELETE)

| Method | CRUD Action | Body? | Safe (Read-Only)? | Idempotent? |
| :--- | :--- | :---: | :---: | :---: |
| **GET** | Read / fetch | No | Yes | Yes |
| **POST** | Create / trigger action | Yes | No | **No** |
| **PUT** | **Full replacement** of resource | Yes | No | Yes |
| **PATCH** | **Partial update** (specific fields) | Yes | No | Usually no* |
| **DELETE** | Remove resource | Usually no | No | Yes |

* **Idempotency:** Repeating the exact same request 1 time or 10 times leaves the **server in the same final state** (status codes can change—e.g., `DELETE /orders/99` returns `200`, then `404`, and is *still* idempotent because order 99 remains deleted).
* **Why `POST /orders` is NOT Idempotent:** The server generates a new ID each time → firing it twice creates **two separate orders** and changes server state again.
* **`PUT` vs. `PATCH`:** Omitting a field in `PUT` overwrites it with `null`/default (or causes a `400`). Use `PATCH` when updating just one field (like a profile picture URL).
* **AI / RAG Tie-In — Why `POST /ask` instead of `GET`?**
  1. Prompts + chat history are large and belong in a **JSON body** (URLs have length limits).
  2. `GET` URLs get saved in **browser history and server logs** (privacy leak).
  3. `GET` responses can be **cached** by browsers/proxies, which doesn't fit dynamic LLM answers.

---

## 3. HTTP Status Codes
* **`2xx` = Success** | **`4xx` = Client Error** *(don't blindly retry)* | **`5xx` = Server Error** *(safe to retry if idempotent)*

| Code | Name | Meaning / When to Return |
| :--- | :--- | :--- |
| **200** | OK | Standard success (`GET`, `PUT`, `PATCH`, `DELETE`) |
| **201** | Created | New resource successfully created (`POST /users`, `POST /documents`) |
| **400** | Bad Request | Invalid/malformed client input or missing required field |
| **401** | Unauthorized | **Not authenticated** ("Who are you?") — missing, invalid, or expired token/key |
| **403** | Forbidden | **Authenticated, but not allowed** — valid identity, missing role/permission (e.g., Free user calling Pro route) |
| **404** | Not Found | Route or specific resource doesn't exist |
| **500** | Internal Server Error | Unhandled server crash / DB or downstream outage |
| **429** | Too Many Requests | *(AI bonus)* Hit LLM API rate limit |

* **Validation Best Practice:** Never let bad client JSON crash your server with a `500`—validate input and return `400` (prevents false server-outage alerts and stops clients from retrying broken payloads).

---

## 4. Payload (Request & Response Body)
* **Definition:** The actual business data inside the **body** of a request (`POST`/`PUT`/`PATCH`) or response (any method). **Headers are metadata, never payload.**
* **Why JSON > XML:** Lightweight, human-readable, fast to parse, and maps directly to JS objects and Python dicts.
* **Uploading Binary Files (PDFs, Images):** Use `Content-Type: multipart/form-data` — this **replaces** JSON as the body format (never "inside JSON"; only use Base64 strings if forced to embed a small file in JSON).
* **AI / RAG Tie-In:** LLM APIs take a JSON request payload (`model`, `messages`, `temperature`, `tools`) and return a JSON response payload (generated text, token usage, or structured `tool_call`).

---

## 5. Headers, Query Params, Path Params

| Mechanism | Placement | Required? | Purpose | Example |
| :--- | :--- | :---: | :--- | :--- |
| **Path Params** | Inside URL path | Yes | Identify a specific resource | `/workspaces/12/documents` |
| **Query Params** | After `?` (joined by `&`) | Optional | Filter, sort, search, paginate | `?tag=finance&limit=3` |
| **Headers** | Request/Response metadata | Depends | Auth, format, caching | `Authorization: Bearer <token>` |

* **Key Headers:**
  * `Authorization: Bearer <token>` *(note exact spelling, colon, no quotes)*
  * `Content-Type`: Format of the body **I am sending** (e.g., `application/json`).
  * `Accept`: Format **I want back in the response**.
* **Security Rule:** Never put API keys or tokens in query params—URLs are logged by default in browser history, proxies, and web server access logs, whereas `Authorization` headers are not.
* **Complete Example:**
  ```http
  GET /stores/7/products?category=electronics&sort=price_asc&limit=5
  Authorization: Bearer <jwt_token>
  ```

---

## 6. Authentication & Authorization
* **Authentication (AuthN):** *"Who are you?"* → proves identity → fails with **`401`**.
* **Authorization (AuthZ):** *"What are you allowed to do?"* → checks roles/scopes → fails with **`403`**.

| Mechanism | One-Line Definition | Real-World / AI Use Case |
| :--- | :--- | :--- |
| **API Key** | Static secret identifying the calling *application* (not a user) for billing & rate limits. | Backend calling Gemini/OpenAI API (stored in `.env`, never frontend). |
| **Token (Bearer)** | Temporary credential issued after login, sent in `Authorization: Bearer <token>`. | Keeping users logged in without resending passwords. Pair short-lived **access** + long-lived **refresh** tokens. |
| **JWT** | Self-contained, digitally **signed** token format (`header.payload.signature`) carrying claims (userId, role) for **stateless** verification without a DB lookup. | Stateless REST APIs & microservices. |
| **OAuth 2.0** | **Authorization framework** granting third-party apps limited, revocable, scoped access without sharing passwords. (**OIDC** adds login/AuthN on top.) | AI agent reading a user's Google Drive or Calendar; "Sign in with Google". |

* **Critical JWT Facts:**
  * **Signed ≠ Encrypted:** Signature prevents **tampering**, *not* reading. Payload is only Base64-encoded (anyone can decode it) → **never put passwords or secrets inside a JWT**.
  * **Main Downside:** Hard to revoke immediately before expiry without adding server-side state (e.g., a Redis blocklist).
* **JWT vs. OAuth Trap:** They aren't competitors — **OAuth** is the *authorization flow/framework*; **JWT** is a *token format* that OAuth frequently issues.

---

## 7. Other API Tools (`curl`, Swagger, `pytest` + `requests`)

| Tool | What It Is | Best Used For |
| :--- | :--- | :--- |
| **`curl`** | Command-line HTTP client. Key flags: **`-X`** (method), **`-H`** (header), **`-d`** (data/body). | Quick sanity checks & debugging on headless/SSH Linux servers (e.g., AWS EC2 `/health`). |
| **Swagger UI (OpenAPI)** | Interactive browser docs generated from an **OpenAPI** JSON/YAML spec ("Try it out"). | Sharing API contracts with frontend/QA; auto-generated at `/docs` in FastAPI. |
| **`pytest` + `requests`** | Python libraries (`requests` sends HTTP calls; `pytest` runs `assert` checks). | **Automated regression testing in CI/CD** so broken endpoints never reach production. |

* **Quick `curl` Syntax:**
  ```bash
  curl -X POST http://localhost:8000/ask \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer <token>" \
    -d '{"question": "What is RAG?"}'
  ```
* **OpenAPI vs. Swagger:** **OpenAPI** = the standard specification format; **Swagger UI** = the visual tool that renders it.

---

## Last-Minute Red-Flag Checklist (Personal Traps to Watch Out For)
1. **REST = *Representational* State Transfer** (not "Representative").
2. **Stateless scaling headline:** Say *"any server behind a load balancer can handle any request → horizontal scaling"* (not "saves compute remembering auth").
3. **Payload = body ONLY** (applies to *both* request & response bodies; never includes headers).
4. **Idempotency = same *server state*** (never say "same response"; `DELETE` returning `200` then `404` is still idempotent).
5. **`POST` creates a resource → return `201 Created`** (not `200`).
6. **Why `POST /ask` for RAG/LLM:** Always give the 3 concrete reasons — **JSON body**, **no URL log leaks**, **no `GET` caching**.
7. **`multipart/form-data` *replaces* JSON** for PDF/image uploads (it does not go "inside JSON").
8. **`Accept` header** = format wanted in the **response** (not the request).
9. **Don't drop Path Params when writing URLs:** Specific parent/item ID → path param (`/workspaces/12/documents`); filters → query params (`?tag=finance&limit=3`); auth → `Authorization: Bearer <token>`.
10. **JWT security:** Signed stops **tampering**, not **reading** (Base64 is readable).
11. **OAuth 2.0 = Authorization framework** (delegated scoped access); **OIDC** = login/Authentication layer; **JWT** = token format.