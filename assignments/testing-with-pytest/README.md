# 📘 Assignment: Testing Python Programs with pytest
## 🎯 Objective
Learn how to write automated tests with pytest to check Python functions and a FastAPI application. Practice confirming expected behavior, checking edge cases, and detecting API errors.
## 📝 Tasks
### 🛠️ Write Unit Tests for Python Functions
#### Description
Create a pytest test file for the `is_even()` function from the Python Basics assignment. Write tests that check both even and odd numbers, including zero and a negative number.
#### Requirements
Completed program should:
- Store the tests in a file whose name starts with `test_`.
- Use `assert` statements to check the expected result for even and odd inputs.
- Include tests for zero and at least one negative integer.
- Run the tests with `python -m pytest` and confirm they pass.
### 🛠️ Test FastAPI Book Endpoints
#### Description
Use FastAPI's `TestClient` to write automated tests for the book catalog API from the REST APIs assignment. Check that the endpoints return the expected data and status codes.
#### Requirements
Completed program should:
- Create a `TestClient` for the FastAPI application.
- Test that `GET /books` returns a successful response with the book list.
- Test that `GET /books/{book_id}` returns the requested book and that an unknown ID returns HTTP 404.
- Test that `POST /books` creates a book with HTTP 201 and that a request missing a required field is rejected.
- Run the tests with `python -m pytest` and confirm they pass.
