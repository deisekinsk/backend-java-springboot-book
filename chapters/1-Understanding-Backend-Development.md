# Chapter 01 — Understanding Backend Development

<p align="center">
  <img src="../static/backend_developing.jpg" alt="Spring Boot JSON Data Flow 1" width="600">
</p>

Backend development is about building the logic and services that power an application behind the scenes.

## 1. Client-Server Architecture

A web application commonly follows a client-server architecture.

- **Client:** The application interface used by the user, such as a web browser.
- **Server:** Receives requests, processes business logic and returns responses.
- **Data source:** Provides the information requested by the application.

---

### How it works

<p align="center">
  <img src="../static/Spring Boot JSON Data Flow-2026-12-17-024154.png" alt="Spring Boot JSON Data Flow 1" width="600">
</p>

### 🛠️ In practice

To put theory into practice, we will use the fortune-cookie-java project—a web application built with Java and Spring Boot—as a practical example throughout this guide.
⚙️| Repository: https://github.com/deisekinsk/fortune-cookie-java
💻| Live application: https://acaraje-da-sorte.onrender.com/

When someone opens Acarajé da Sorte:

1. The browser loads the application interface.
2. JavaScript requests a random message from the backend.
3. Spring Boot processes the request.
4. The server retrieves a message.
5. The browser displays the result.

The client does not need to know how the server retrieves the message. It only needs to understand the response.

## 2. HTTP — How Clients and Servers Communicate

**HTTP (Hypertext Transfer Protocol)** is the communication protocol used by clients and servers on the web.

A client sends an HTTP request, and the server returns an HTTP response.

### Request and response cycle


<p align="center">
  <img src="../static/Spring Boot JSON Data Flow-2026-12-17-024725.png" alt="Spring Boot JSON Data Flow 1" width="600">
</p



### Anatomy of an HTTP request

Example:

```http
GET /api/sentences/random HTTP/1.1
Host: acaraje-da-sorte.onrender.com
Accept: application/json
```

| Part | Meaning |
|---|---|
| `GET` | HTTP method |
| `/api/sentences/random` | Requested resource path |
| `HTTP/1.1` | HTTP protocol version |
| `Host` | Server address |
| `Accept` | Expected response format |

### HTTP methods

HTTP methods describe the action a client wants to perform.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get a random message |
| POST | Create data | Add a new message |
| PUT | Replace data | Update a message |
| PATCH | Partially update data | Change a message text |
| DELETE | Remove data | Delete a message |

In Acarajé da Sorte, we use GET because the application only retrieves messages.

## 3. HTTP Responses and Status Codes

After processing a request, the server returns a response.

An HTTP response usually contains:
- A status code.
- Headers describing the response.
- A body containing the returned data, when applicable.

### Example response

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 1,
  "text": "Believe in the possibilities ahead."
}
```

### Common HTTP status codes

| Code | Meaning | When it happens |
|---|---|---|
| 200 | OK | Request completed successfully |
| 201 | Created | A resource was created |
| 204 | No Content | Request succeeded without a response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication is required or invalid |
| 403 | Forbidden | Access is not permitted |
| 404 | Not Found | Resource does not exist |
| 500 | Internal Server Error | Unexpected server error |

**Remember:** A successful HTTP response does not necessarily mean the server returned the data the user expected. Always consider both the status code and the response body.

## 4. REST APIs

REST (Representational State Transfer) is an architectural style for designing networked applications.

A REST API exposes resources through URLs and uses HTTP methods to interact with them.

For example, a message is a resource in Acarajé da Sorte.

### API endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/sentences/random` | Retrieves a random message |
| GET | `/api/sentences/1` | Retrieves the message with ID 1 |

### Resource representation

The API returns a JSON representation of the requested resource:

```json
{
  "id": 1,
  "text": "Believe in the possibilities ahead."
}
```

The client receives structured data without needing to know how the backend stores or retrieves it.

## 5. Connecting the Frontend to the Backend

The browser can communicate with the backend using JavaScript's Fetch API.

### JavaScript — Fetch API

```javascript
async function getRandomSentence() {
    const response = await fetch("/api/sentences/random");

    if (!response.ok) {
        throw new Error("Could not retrieve a sentence");
    }

    const sentence = await response.json();

    document.getElementById("sentence").textContent =
        sentence.text;
}
```

What happens here?

1. `fetch()` sends an HTTP request.
2. `await` waits for the response.
3. `response.ok` checks whether the HTTP status indicates success.
4. `response.json()` converts the JSON response into a JavaScript object.
5. The message is displayed on the page.

## 6. A REST Endpoint in Java

Now let's look at the backend side.

Using Spring Boot, a controller can expose an HTTP endpoint with a simple Java method.

```java
@RestController
@RequestMapping("/api/sentences")
public class SentenceController {

    private final SentenceService sentenceService;

    public SentenceController(SentenceService sentenceService) {
        this.sentenceService = sentenceService;
    }

    @GetMapping("/random")
    public Sentence getRandomSentence() {
        return sentenceService.getRandomSentence();
    }
}
```

A few important annotations:

| Annotation | Purpose |
|---|---|
| `@RestController` | Defines a REST controller |
| `@RequestMapping` | Defines the base URL |
| `@GetMapping` | Maps an HTTP GET request to a method |

The controller receives the request and delegates the operation to the service.

It does not need to know how messages are stored or selected.

### The complete communication flow
<p align="center">
  <img src="../static/Spring Boot JSON Data Flow-2026-12-17-025526.png" alt="Spring Boot JSON Data Flow 1" width="600">
</p>


## Key Takeaways

- Client-server architecture separates the user interface from backend processing.
- HTTP defines how clients and servers exchange requests and responses.
- HTTP methods describe the intended action.
- Status codes communicate the result of a request.
- REST organizes API interactions around resources.
- Fetch API allows JavaScript to consume backend endpoints.
- Spring Boot controllers expose HTTP endpoints in Java.

## Practical Challenge

Open the Acarajé da Sorte application and inspect its API.

**Live application:** https://acaraje-da-sorte.onrender.com/

Try these endpoints:

```text
/api/sentences/random
/api/sentences/1
```

Observe the JSON response and identify:

- The HTTP method.
- The endpoint.
- The status code.
- The response body.

Then explain how the browser uses that response to display a message.

---

**Next chapter:** Java for Backend Development — Classes, Objects, Methods, Interfaces and Collections.
