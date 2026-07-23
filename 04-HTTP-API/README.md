# The Role of HTTP and API in Client-Server Architecture

## Overview

This document breaks down the fundamental mechanics of modern client-server architecture. It covers two main topics:

- **The Role of HTTP:** How requests travel from a client application to a cloud server, and how HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) structure those requests.
- **The Role of the API:** How a server processes incoming requests through an API, handles user authentication, interacts with databases, and returns formatted JSON data back to the client.

## The Role of the HTTP

[To know about more HTTP in details, click the link](#the-role-of-http-in-client-server-architecture)

In modern client-server architecture, the browser or mobile application (client) initiates communication with a remote server computer (such as AWS):

- **Request Creation:** The client constructs an HTTP request packet in the background.
- **Request Preparation:** The request packet is structured around standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
- **Transmission via Operating System:** The operating system's network layer handles the transmission lifecycle:
  - **DNS Lookup:** Resolves the domain name to the target server's IP address.
  - **TCP/IP Handshake:** Establishes a stable, reliable connection with the remote server.
  - **Transport:** Streams data packets across the internet.
  - **Routing:** Traverses intermediate routers and switches until reaching the destination infrastructure.

## The Role of the API

### What is an API?

An API (Application Programming Interface) is the core code and logic written to handle backend execution. Frameworks like **Django** or **Node.js (Express)** are used directly to build and manage these API layers.

### Core Responsibilities

1. **Reception:** Ingesting incoming HTTP requests from clients.
2. **Authentication & Authorization:** Validating user credentials and tokens (e.g., JWT verification).
3. **Database Interaction:** Communicating with databases (such as **PostgreSQL** or **MongoDB**) to query, persist, or modify data.
4. **Data Transformation:** Processing business logic and structuring responses into standard JSON format.
5. **Response Delivery:** Passing processed payloads back to the HTTP protocol for transmission to the client browser.

# An API Example: Profile Endpoint

## Overview

This code snippet demonstrates a practical Express.js API endpoint (`GET /api/profile`) that mirrors the core responsibilities of modern server-side architecture: receiving requests, verifying authentication tokens, interacting with the database, and responding with structured JSON.

---

## Code Example

```javascript
// 1. Receive incoming HTTP GET request
app.get("/api/profile", async (req, res) => {
  try {
    // 2. Check if the user is authenticated (verify token)
    const token = req.headers.authorization?.split(" ")[1];
    const decodedUser = verifyToken(token);
    if (!decodedUser) {
      return res.status(401).json({ error: "Unauthorized" });
    }

    // 3. Interact with the database (e.g., MongoDB / PostgreSQL)
    const userProfile = await Database.findById(decodedUser.id);

    // 4. Process data and format into JSON, then hand back to HTTP
    return res.status(200).json({
      success: true,
      data: userProfile,
    });
  } catch (error) {
    return res.status(500).json({ error: "Internal Server Error" });
  }
});
```

# Types of APIs (Categorized Guide)

> **API (Application Programming Interface):** An API is a communication medium between two software systems that allows them to exchange data following specific rules.

---

## 1. Architecture / Protocol-Based APIs

- **REST API (Representational State Transfer):** Resource-based API using HTTP protocol and JSON format.
  - _Methods:_ `GET`, `POST`, `PUT`, `DELETE`
  - _Examples:_ GitHub REST API, OpenWeather API
- **SOAP API (Simple Object Access Protocol):** XML-based protocol requiring strict standards, often used in enterprise and banking.
- **GraphQL API:** Allows clients to request precisely the data they need in a single query.
  - _Examples:_ GitHub GraphQL API, Shopify GraphQL API
- **gRPC API:** High-performance framework by Google using Protocol Buffers, ideal for microservices.
- **RPC API (Remote Procedure Call):** Executes functions directly on a remote server (e.g., JSON-RPC, XML-RPC).
- **WebSocket API:** Enables real-time, two-way communication (e.g., WhatsApp, Live Cricket Scores).
- **Webhook:** Automatically pushes data to another server when a specific event occurs (e.g., Stripe Payment Success, GitHub Push).

---

## 2. Access-Based APIs

- **Public API:** Available for anyone to use (e.g., Google Maps API).
- **Private API:** Restricted strictly to internal organization use (e.g., Bank Internal API).
- **Partner API:** Shared only with specific business partners (e.g., Amazon Seller API).
- **Composite API:** Combines multiple API calls into a single request (e.g., Order + Payment + Shipping).

---

## 3. Communication-Based APIs

- **Synchronous API:** Request is sent and response is received immediately (e.g., Login API).
- **Asynchronous API:** Response is processed and returned later (e.g., Video Processing, Email Sending).
- **Streaming API:** Continuously streams live data feeds (e.g., Live Stock Market).
- **Event-Driven API:** Triggers actions automatically based on system events.

---

## 4. Platform-Based APIs

- **Web API:** REST and GraphQL APIs.
- **Library API:** Functions built into programming libraries (e.g., Python `math.sqrt()`).
- **Operating System API:** Windows API, POSIX API.
- **Database API:** JDBC, ODBC.
- **Browser API:** Geolocation, Fetch, Local Storage.
- **Hardware API:** Camera, Bluetooth, GPS.
- **Cloud API:** AWS, Azure, Google Cloud APIs.

---

## 5. Data Format-Based APIs

- **JSON API:** Exchanges data in JSON format.
- **XML API:** Exchanges data in XML format.
- **Protobuf API:** Binary data format used primarily in gRPC.
- **Binary API:** Transfers data in raw binary format.

---

## 6. Security-Based APIs

- **API Key:** Passed via headers (`x-api-key`).
- **Basic Authentication:** Username and Password combination.
- **OAuth:** Delegated third-party authorization (e.g., Login with Google).
- **JWT Authentication:** Uses bearer tokens for secure sessions.
- **OpenID Connect (OIDC):** Identity verification layer built on top of OAuth.

---

## 7. Purpose-Based APIs

| API Category         | Examples         |
| :------------------- | :--------------- |
| **Payment API**      | Stripe, PayPal   |
| **Maps API**         | Google Maps API  |
| **Weather API**      | OpenWeather API  |
| **Email API**        | SendGrid         |
| **SMS API**          | Twilio           |
| **AI API**           | OpenAI API       |
| **File Storage API** | Google Drive API |
| **Video API**        | YouTube Data API |

---

## 🌟 Most Important APIs for Interviews

- ✅ REST API
- ✅ SOAP API
- ✅ GraphQL API
- ✅ gRPC API
- ✅ WebSocket API
- ✅ Webhook
- ✅ Public, Private, & Partner APIs
- ✅ Composite API
- ✅ Synchronous & Asynchronous APIs
- ✅ API Key, OAuth, & JWT Authentication
