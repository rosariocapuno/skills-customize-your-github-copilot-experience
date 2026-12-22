# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API for a book catalog using FastAPI. Practice defining routes, using path parameters, validating request data, and returning appropriate HTTP responses.

## 📝 Tasks

### 🛠️ Create Book Listing and Detail Endpoints

#### Description
Create a FastAPI application for a book catalog. Add endpoints that let a client list all books and retrieve a single book by its ID.

#### Requirements
Completed program should:

- Create a FastAPI application that can be run with an ASGI server.
- Implement `GET /books` to return the available books.
- Implement `GET /books/{book_id}` to return one book by ID, or an HTTP 404 response if it does not exist.


### 🛠️ Add Books with Validated Requests

#### Description
Allow clients to add books to the catalog by sending JSON data. Use a Pydantic model so FastAPI can validate each request body.

#### Requirements
Completed program should:

- Define a request model with required `title` and `author` fields.
- Implement `POST /books` to validate the request and add a new book to the catalog.
- Return the created book with a unique ID and an HTTP 201 status code.
