# Book Management API

A simple REST API built with Express.js for managing books.

## Features

- GET /books - Retrieve all books
- POST /books - Add a new book
- PUT /books/:id - Update an existing book
- DELETE /books/:id - Delete a book

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
node index.js
```

The server will start on `http://localhost:3000`

## API Endpoints

### GET /books
Returns all books in the system.

**Response:**
```json
[
  {
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald"
  },
  {
    "id": 2,
    "title": "To Kill a Mockingbird",
    "author": "Harper Lee"
  }
]
```

### POST /books
Adds a new book to the system.

**Request Body:**
```json
{
  "title": "New Book Title",
  "author": "Author Name"
}
```

**Response:**
```json
{
  "id": 4,
  "title": "New Book Title",
  "author": "Author Name"
}
```

### PUT /books/:id
Updates an existing book by ID.

**Request Body:**
```json
{
  "title": "Updated Book Title",
  "author": "Updated Author Name"
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Updated Book Title",
  "author": "Updated Author Name"
}
```

### DELETE /books/:id
Deletes a book by ID.

**Response:**
```json
{
  "message": "Book deleted successfully",
  "deletedBook": {
    "id": 1,
    "title": "Book Title",
    "author": "Author Name"
  }
}
```

## Testing with Postman

1. **GET all books:**
   - Method: GET
   - URL: `http://localhost:3000/books`

2. **Add a new book:**
   - Method: POST
   - URL: `http://localhost:3000/books`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
   ```json
   {
     "title": "Pride and Prejudice",
     "author": "Jane Austen"
   }
   ```

3. **Update a book:**
   - Method: PUT
   - URL: `http://localhost:3000/books/1`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
   ```json
   {
     "title": "Updated Title",
     "author": "Updated Author"
   }
   ```

4. **Delete a book:**
   - Method: DELETE
   - URL: `http://localhost:3000/books/1`

## Sample Data

The API comes with 3 sample books:
- The Great Gatsby by F. Scott Fitzgerald
- To Kill a Mockingbird by Harper Lee
- 1984 by George Orwell 