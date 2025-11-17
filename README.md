



# Book Management API

A simple RESTful API built with Express.js that allows you to manage a collection of books. You can perform basic CRUD (Create, Read, Update, Delete) operations on an in-memory book list.



## Features

- Retrieve a list of all books.  
- Fetch a single book by ID.  
- Add new books to the collection.  
- Update existing book information.  
- Delete books by ID.  
- Handles errors and invalid requests gracefully.

***

## Technologies Used

- **Node.js** – JavaScript runtime environment.  
- **Express.js** – For creating server and routing.  
- **Nodemon (optional)** – For automatic server restart during development.  

***

## Installation and Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/book-api.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd book-api
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Run the server**
   ```bash
   node app.js
   ```
   or, for development:
   ```bash
   npx nodemon app.js
   ```

5. **View the app**
   Open your browser or use a tool like **Postman** to access:
   ```
   http://localhost:3000
   ```

***

## API Endpoints

| Method | Endpoint       | Description                 | Example Request Body |
|--------|----------------|-----------------------------|----------------------|
| GET    | `/books`       | Retrieve all books          | N/A |
| GET    | `/books/:id`   | Get a specific book by ID   | N/A |
| POST   | `/books`       | Add a new book              | {"title": "1984", "author": "George Orwell"} |
| PUT    | `/books/:id`   | Update an existing book by ID | {"title": "Updated Title"} |
| DELETE | `/books/:id`   | Delete a book by ID         | N/A |

***

## Example Usage

### 1. Get all books
```bash
GET http://localhost:3000/books
```

### 2. Get a book by ID
```bash
GET http://localhost:3000/books/1
```

### 3. Add a new book
```bash
POST http://localhost:3000/books
Content-Type: application/json
{
  "title": "Atomic Habits",
  "author": "James Clear"
}
```

### 4. Update a book
```bash
PUT http://localhost:3000/books/2
Content-Type: application/json
{
  "author": "Robert Martin (Updated)"
}
```

### 5. Delete a book
```bash
DELETE http://localhost:3000/books/3
```

CODE


const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.use(express.json());


let books = [
  { id: 1, title: "The Alchemist", author: "Paulo Coelho" },
  { id: 2, title: "Clean Code", author: "Robert C. Martin" },
  { id: 3, title: "Eloquent JavaScript", author: "Marijn Haverbeke" }
];

function nextId() {
  return books.length ? Math.max(...books.map(b => b.id)) + 1 : 1;
}


app.get('/books', (req, res) => {
  res.json(books);
});


app.get('/books/:id', (req, res) => {
  const id = Number(req.params.id);
  const book = books.find(b => b.id === id);
  if (!book) return res.status(404).json({ error: 'Book not found' });
  res.json(book);
});


app.post('/books', (req, res) => {
  const { title, author } = req.body;
  if (!title || !author) {
    return res.status(400).json({ error: 'title and author are required' });
  }
  const book = { id: nextId(), title, author };
  books.push(book);
  res.status(201).json(book);
});

app.put('/books/:id', (req, res) => {
  const id = Number(req.params.id);
  const { title, author } = req.body;
  const index = books.findIndex(b => b.id === id);
  if (index === -1) return res.status(404).json({ error: 'Book not found' });
  if (!title && !author) {
    return res.status(400).json({ error: 'Provide title or author to update' });
  }
  const updated = { ...books[index], ...(title && { title }), ...(author && { author }) };
  books[index] = updated;
  res.json(updated);
});

app.delete('/books/:id', (req, res) => {
  const id = Number(req.params.id);
  const index = books.findIndex(b => b.id === id);
  if (index === -1) return res.status(404).json({ error: 'Book not found' });
  const removed = books.splice(index, 1)[0];
  res.json(removed);
});


app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});

app.listen(port, () => {
 console.log(`Server running on http://localhost:${port}`);

});

OUTPUT
![Uploading Screenshot 2025-11-17 210132.png…]()



