
REST API Documentation for Beginners

1. Introduction

An API (Application Programming Interface) allows two software applications to communicate with each other.

A REST API is an API that follows REST (Representational State Transfer) principles. It allows applications to exchange information over the internet using HTTP requests.

This guide introduces REST APIs and explains how developers can interact with them.

2. API Base URL

For this tutorial, we will use a public testing API.

Base URL:

"https://jsonplaceholder.typicode.com"

This service provides sample data for learning and testing API requests.

3. API Endpoint

An endpoint is a specific URL where an API resource can be accessed.

Endpoint: "/posts/1"

HTTP Method: GET

Full URL:

"https://jsonplaceholder.typicode.com/posts/1"

This endpoint retrieves a post with ID 1.

4. Common HTTP Methods

REST APIs use different HTTP methods to perform operations.

- GET: Retrieves information from a server.
- POST: Creates new information.
- PUT: Replaces an existing resource.
- PATCH: Updates part of an existing resource.
- DELETE: Removes a resource.

5. Example API Request

To retrieve a post, send a GET request to:

"https://jsonplaceholder.typicode.com/posts/1"

Example using Python:

import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.get(url)

print(response.status_code)
print(response.json())

6. Example JSON Response

A successful request returns information in JSON format.

{
  "userId": 1,
  "id": 1,
  "title": "Example post title",
  "body": "This is an example post body."
}

The response contains:

- "userId": The ID of the user who created the post.
- "id": The unique ID of the post.
- "title": The title of the post.
- "body": The content of the post.

7. HTTP Status Codes

HTTP status codes indicate the result of an API request.

Status code| Meaning
200| OK – Request successful
201| Created – Resource created
400| Bad Request
401| Unauthorized
403| Forbidden
404| Not Found
500| Internal Server Error

8. Understanding JSON

JSON means JavaScript Object Notation.

It is a lightweight format used to exchange data between applications.

JSON supports:

- Strings
- Numbers
- Booleans
- Arrays
- Objects
- Null values

9. Error Handling

Developers should check API responses to identify errors.

Example:

import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()

    data = response.json()
    print(data)

except requests.exceptions.RequestException as error:
    print("An error occurred:", error)

This example handles request errors and displays useful information.

10. API Authentication

Some APIs require authentication before users can access protected resources.

Common authentication methods include:

- API Key: A unique key used to identify an application.
- Bearer Token: A token sent with a request to authorize access.
- Basic Authentication: Uses a username and password.
- OAuth 2.0: An authorization framework that allows controlled access to resources.

Authentication requirements depend on the API provider.

11. API Parameters

Parameters allow developers to send additional information with API requests.

Common types include:

Path Parameters

These identify a specific resource.

Example:

"/posts/1"

Here, "1" identifies the post.

Query Parameters

These filter or customize results.

Example:

"/posts?userId=1"

This requests posts belonging to user ID 1.

Header Parameters

Headers provide additional information about a request.

Example:

"Content-Type: application/json"

12. Request Body

A request body contains data sent to an API, commonly when creating or updating a resource.

Example JSON request body:

{
  "title": "Learning REST APIs",
  "body": "I am learning technical writing.",
  "userId": 1
}

13. Best Practices for API Documentation

Good API documentation should:

1. Use clear and simple language.
2. Explain every endpoint.
3. Include HTTP methods.
4. Provide request and response examples.
5. Explain authentication requirements.
6. Document possible errors.
7. Use consistent formatting.
8. Keep information accurate and updated.

14. Conclusion

REST APIs help software applications communicate and exchange data.

Understanding HTTP methods, endpoints, JSON, authentication, parameters, and status codes is important for developers and technical writers.

This project demonstrates beginner-level technical writing through structured explanations, practical examples, and developer-focused documentation.

Project: REST API Documentation for Beginners

Portfolio: Technical Writing Portfolio
