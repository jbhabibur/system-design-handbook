# 1️⃣ What is a REST API?

In short:

- Your mobile app or browser sends a **Request**.
- The server processes that request and sends back a **Response**.
- This communication happens through a **REST API**.

It is the most popular architectural style for designing networked applications and web services. The full meaning of REST API is `Representational State Transfer` API.

## Ⓐ Example:

Imagine you open a weather app.

1. The app sends a request to the server: "What is the weather in Dhaka?"
2. The server replies in JSON format:

```json
{
  "city": "Dhaka",
  "temperature": 31,
  "condition": "Sunny"
}
```

3. The app uses this information to show you the weather.

## Ⓑ Common HTTP Methods in REST API:

- **GET** – Retrieve data
- **POST** – Create new data
- **PUT** – Completely update existing data
- **PATCH** – Partially update data
- **DELETE** – Delete data

## Ⓒ Example of a REST API URL:

```http
GET https://api.example.com/users/1
```

This can return the user information where `id = 1`.

# 2️⃣ The word "Representational" in REST comes from "Representation," which means a presentation of a resource.

The core idea of REST is that the client does not get the actual resource (data) directly; instead, it gets a representation of that resource.

## Ⓐ Example:

Suppose there is a user on the server:

- Name: Rahim
- Age: 25
- Email: rahim@example.com
- Password: (Hidden)

When the client makes a request:

```http
GET /users/1
```

The server can respond like this:

```json
{
  "name": "Rahim",
  "age": 25,
  "email": "rahim@example.com"
}
```

This is not the actual user object, but rather a representation of the user. Here, the password is not sent because it is not needed.

## Ⓑ The same resource can be represented in different ways, such as:

- JSON (Most commonly used)
- XML
- HTML
- Plain Text

This means the same user resource can be sent in JSON or XML format. That is why it is called **Representational State Transfer**:

- **Representational** – Transferring a representation of the resource.
- **State** – The current state of the resource (such as current user data).
- **Transfer** – Transferring that representation between the client and the server.

In short, it is called "Representational" because REST sends a representation of the resource (such as JSON or XML) to the client instead of the actual resource.

# 3️⃣ API Endpoint Examples for HTTP Methods

Here are examples of API endpoints for each of the core HTTP methods using a standard `/users` resource.

## Ⓐ GET (Retrieve Data)

Used to fetch one or multiple resources from the server.

- **Endpoint URL:** `GET /api/v1/users`
  - _Description:_ Retrieves a list of all users.
- **Endpoint URL:** `GET /api/v1/users/1`
  - _Description:_ Retrieves details for a specific user where `id = 1`.

## Ⓑ POST (Create New Data)

Used to submit new data to the server to create a resource.

- **Endpoint URL:** `POST /api/v1/users`
  - _Description:_ Creates a new user account.
  - **Request Body Example (JSON):**
    ```json
    {
      "name": "Karim",
      "email": "karim@example.com",
      "age": 28
    }
    ```

## Ⓒ. PUT (Complete Update)

Used to replace an entire existing resource with new data. If a field is omitted, it might be cleared or set to default.

- **Endpoint URL:** `PUT /api/v1/users/1`
  - _Description:_ Fully updates the user with `id = 1`.
  - **Request Body Example (JSON):**
    ```json
    {
      "name": "Rahim Ahmed",
      "email": "rahim.ahmed@example.com",
      "age": 26
    }
    ```

## Ⓓ PATCH (Partial Update)

Used to update only specific fields of an existing resource without changing the rest of the data.

- **Endpoint URL:** `PATCH /api/v1/users/1`
  - _Description:_ Updates only the email address for the user with `id = 1`.
  - **Request Body Example (JSON):**
    ```json
    {
      "email": "new_rahim@example.com"
    }
    ```

## Ⓔ DELETE (Remove Data)

Used to delete a resource from the server.

- **Endpoint URL:** `DELETE /api/v1/users/1`
  - _Description:_ Deletes the user account where `id = 1`.

# 4️⃣ Advantages and Disadvantages of REST API

## Ⓐ Advantages:

1. **Independent (Decoupled Architecture):**
   - The frontend and backend can be developed, updated, and scaled independently.
2. **Flexible (Multiple Formats):**
   - Supports multiple data formats like JSON, XML, HTML, and Plain Text [cite: 2]. JSON is lightweight and most commonly used [cite: 2].
3. **Scalable and Performance-Friendly:**
   - Supports caching of responses to reduce server load and improve speed.
4. **Stateless:**
   - Every request from the client must contain all the necessary information for the server to understand and process it. This makes scaling easier.
5. **Easy to Test:**
   - Can be easily tested using standard tools like Postman, cURL, or directly in web browsers.

## Ⓑ Disadvantages:

1. **Over-fetching or Under-fetching:**
   - A standard `GET` endpoint might return more data than needed (over-fetching) or not enough data, requiring multiple requests (under-fetching).
2. **No Built-in State Management:**
   - Because it is stateless, maintaining session state requires extra implementation using tokens (like JWT) or sessions.
3. **Multiple Requests for Complex Data:**
   - Fetching deeply nested or related resources might require multiple API calls to different endpoints.
4. **Over-reliance on HTTP:**
   - Limited strictly to the HTTP protocol request-response model, making real-time two-way communication (like WebSockets) harder to implement natively.

# 5️⃣ REST API Writing Guidelines

Following standard REST API design principles makes your API easier to understand, use, and maintain.

## 1. Use Resource-Based URLs

Use **nouns** instead of verbs in your endpoint names.

### Good

```http
GET /users
GET /users/1
POST /users
PUT /users/1
DELETE /users/1
```

### Avoid

```http
GET /getUsers
POST /createUser
DELETE /deleteUser
```

## 2. Use the Correct HTTP Methods

| Method | Purpose                      |
| ------ | ---------------------------- |
| GET    | Retrieve data                |
| POST   | Create a new resource        |
| PUT    | Replace an existing resource |
| PATCH  | Partially update a resource  |
| DELETE | Remove a resource            |

### Example

```http
GET /products
POST /products
GET /products/5
PATCH /products/5
DELETE /products/5
```

## 3. Use JSON for Requests and Responses

### Request

```json
{
  "name": "Rahim",
  "email": "rahim@example.com"
}
```

### Response

```json
{
  "id": 1,
  "name": "Rahim",
  "email": "rahim@example.com"
}
```

## 4. Return Appropriate HTTP Status Codes

| Status Code | Meaning               |
| ----------- | --------------------- |
| 200         | OK                    |
| 201         | Created               |
| 204         | No Content            |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 500         | Internal Server Error |

## 5. Keep Error Responses Consistent

```json
{
  "error": "User not found",
  "status": 404
}
```

Or

```json
{
  "message": "Validation failed",
  "errors": {
    "email": "Email is required"
  }
}
```

## 6. Use Plural Resource Names

### Good

```text
/users
/products
/orders
```

### Avoid

```text
/user
/product
/order
```

## 7. Use Query Parameters for Filtering, Sorting, and Pagination

```http
GET /products?page=1&limit=10
GET /products?category=mobile
GET /products?sort=price
```

## 8. Version Your API

```text
/api/v1/users
/api/v2/users
```

## 9. Use Consistent Naming

```text
/users
/user-orders
/product-categories
```

Choose one naming convention (such as **kebab-case**) and use it consistently across your API.
