# Norn

A simple book tracker. Keep a list of books you want to read, are reading, or have finished, with a rating and a short review for each.
Currently deployed at - https://norn.onrender.com/books   . It doesnt have a login page so currently anyone can add edit and delete any book in there for everyone to see.

## Features

- Add, edit, and delete books
- Search by title
- Filter by status: To Be Read, Currently Reading, Finished
- Rate books from 1 to 5 stars

## Built with

Java 25, Spring Boot, Thymeleaf, PostgreSQL, Maven, Docker

## Run it locally

1. Clone the project:

```
git clone https://github.com/pessimystic/Norn.git
```

2. Set these environment variables with your own PostgreSQL details:

```
DB_URL=jdbc:postgresql://HOST/DBNAME?sslmode=require
DB_USER=your-username
DB_PASSWORD=your-password
```

3. Start the app:

```
./mvnw spring-boot:run
```

4. Open http://localhost:8081/books

## Deployment

Hosted on Render with a Neon PostgreSQL database. Add `DB_URL`, `DB_USER`, and `DB_PASSWORD` as environment variables in Render.
