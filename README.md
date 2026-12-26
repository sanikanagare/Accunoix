Problem Statement 1 – Python Programming

1. API Data Retrieval and Storage

Objective

Fetch book information from an external REST API, store the retrieved information in a local SQLite database, and display the stored records.

Approach

I would use Python's "requests" library to communicate with the external REST API and SQLite3 for persistent storage.

For this implementation, I have selected the Open Library Search API.

API:
"https://openlibrary.org/search.json"

The application performs the following operations:

1. Sends an HTTP GET request to the external API.
2. Retrieves book information in JSON format.
3. Extracts the title, author and publication year.
4. Creates a SQLite database and table if they do not exist.
5. Inserts the retrieved records into the database.
6. Fetches and displays the stored information.

Python Implementation

import requests
import sqlite3

API_URL = "https://openlibrary.org/search.json"

def create_database():
    conn = sqlite3.connect("books.db")

    conn.execute("""
        CREATE TABLE IF NOT EXISTS books (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            author TEXT,
            publication_year INTEGER
        )
    """)

    conn.commit()
    return conn


def fetch_books():
    params = {
        "q": "python programming",
        "fields": "title,author_name,first_publish_year",
        "limit": 20
    }

    try:
        response = requests.get(
            API_URL,
            params=params,
            timeout=15
        )

        response.raise_for_status()

        return response.json().get("docs", [])

    except requests.RequestException as error:
        print("API Error:", error)
        return []


def store_books(conn, books):
    cursor = conn.cursor()

    for book in books:
        title = book.get("title")

        if not title:
            continue

        author = ", ".join(book.get("author_name", []))
        year = book.get("first_publish_year")

        cursor.execute("""
            INSERT INTO books (
                title, author, publication_year
            )
            VALUES (?, ?, ?)
        """, (title, author, year))

    conn.commit()


def display_books(conn):
    cursor = conn.cursor()

    cursor.execute("""
        SELECT title, author, publication_year
        FROM books
    """)

    records = cursor.fetchall()

    for title, author, year in records:
        print(
            f"Title: {title} | "
            f"Author: {author} | "
            f"Year: {year}"
        )


def main():
    conn = create_database()

    try:
        books = fetch_books()

        if books:
            store_books(conn, books)
            print("Books stored successfully!")

        display_books(conn)

    finally:
        conn.close()


if __name__ == "__main__":
    main()

Technologies Used

- Python
- Requests
- SQLite3
- REST API
- JSON

Error Handling and Improvements

I have included HTTP error handling and request timeouts to prevent the application from hanging indefinitely.

Parameterized SQL queries are used to prevent SQL injection. In a production environment, I would additionally implement duplicate-record handling, structured logging, API retry mechanisms and pagination.

---

2. Data Processing and Visualization

Objective

Fetch students' test scores from an API, calculate the average score, and visualize the results using a bar chart.

Assumption

The API returns student information in the following JSON structure:

{
    "students": [
        {"name": "Rahul", "score": 85},
        {"name": "Priya", "score": 90},
        {"name": "Amit", "score": 75},
        {"name": "Sneha", "score": 95},
        {"name": "Rohan", "score": 80}
    ]
}

Approach

1. Retrieve student data using an HTTP GET request.
2. Extract student names and scores.
3. Validate the scores.
4. Calculate the average score.
5. Generate a bar chart using Matplotlib.

Python Implementation

import requests
import matplotlib.pyplot as plt

API_URL = "https://example.com/api/students"

def fetch_student_data():
    try:
        response = requests.get(
            API_URL,
            timeout=15
        )

        response.raise_for_status()

        data = response.json()

        return data.get("students", [])

    except requests.RequestException as error:
        print("API Error:", error)
        return []


def process_data(students):
    valid_students = []

    for student in students:
        try:
            name = student["name"]
            score = float(student["score"])

            if not name or not 0 <= score <= 100:
                continue

            valid_students.append((name, score))

        except (KeyError, TypeError, ValueError):
            continue

    return valid_students


def visualize_data(students):
    if not students:
        print("No valid student data available.")
        return

    names = [student[0] for student in students]
    scores = [student[1] for student in students]

    average = sum(scores) / len(scores)

    print(f"Average Student Score: {average:.2f}")

    plt.figure(figsize=(10, 5))

    plt.bar(names, scores)

    plt.axhline(
        average,
        linestyle="--",
        label=f"Average: {average:.2f}"
    )

    plt.xlabel("Students")
    plt.ylabel("Test Scores")
    plt.title("Student Performance Analysis")

    plt.ylim(0, 100)
    plt.legend()
    plt.tight_layout()

    plt.savefig("student_scores.png")
    plt.show()


def main():
    students = fetch_student_data()
    processed_data = process_data(students)

    visualize_data(processed_data)


if __name__ == "__main__":
    main()

Technologies Used

- Python
- Requests
- Matplotlib
- JSON
- Data Processing

Expected Output

The application displays the average student score and generates a bar chart comparing individual student scores.

In a production environment, I would also add API authentication, response schema validation, logging and handling for missing or inconsistent records.

---

3. CSV Data Import into SQLite Database

Objective

Develop a Python script that reads user information from a CSV file and inserts the records into a SQLite database.

Sample CSV File

"users.csv"

name,email
Rahul,rahul@example.com
Priya,priya@example.com
Amit,amit@example.com
Sneha,sneha@example.com

Python Implementation

import csv
import sqlite3

CSV_FILE = "users.csv"
DATABASE = "users.db"


def create_table(conn):
    conn.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT NOT NULL UNIQUE
        )
    """)

    conn.commit()


def import_csv():
    conn = sqlite3.connect(DATABASE)

    try:
        create_table(conn)

        with open(
            CSV_FILE,
            mode="r",
            encoding="utf-8",
            newline=""
        ) as file:

            reader = csv.DictReader(file)

            with conn:
                for row in reader:

                    name = row.get("name", "").strip()
                    email = row.get("email", "").strip()

                    if not name or not email:
                        continue

                    conn.execute("""
                        INSERT INTO users (name, email)
                        VALUES (?, ?)
                        ON CONFLICT(email) DO NOTHING
                    """, (name, email))

        print("CSV data imported successfully!")

    except (OSError, sqlite3.Error) as error:
        print("Import failed:", error)

    finally:
        conn.close()


if __name__ == "__main__":
    import_csv()

Technologies Used

- Python
- CSV module
- SQLite3
- SQL

Error Handling and Improvements

The implementation validates empty fields and prevents duplicate email entries using a UNIQUE constraint.

I have also used parameterized SQL queries to improve database security.

For larger CSV files, I would implement batch processing and transaction management to improve performance.

---

4. Link to the Most Complex Python Code Written

One of my most challenging Python development experiences involved developing backend services using Django and Django REST Framework.

I have worked on REST API development, database operations, authentication, data validation, notification workflows, and integrations with external services.

GitHub / Project Link: [Insert your actual GitHub repository or sanitized project link]

---

5. Link to the Most Complex Database Code Written

My database experience includes designing relational database structures, implementing relationships, writing complex SQL queries, handling migrations, and optimizing database operations.

I have worked with PostgreSQL and MySQL, including transaction management, filtering, searching, sorting and data integrity.

GitHub / SQL Project Link: [Insert your actual SQL or database project link]

---

Problem Statement 2 – AI, LLM and Machine Learning

1. Self-Assessment of Technical Knowledge

My current self-assessment is:

Technology| Rating| Explanation
LLM| B| Working knowledge of LLM APIs, integration and application development.
Deep Learning| C| Basic understanding of neural networks and deep learning concepts; looking to improve practical implementation.
Artificial Intelligence| B| Experience integrating AI services into backend applications and understanding AI-powered workflows.
Machine Learning| C| Understanding of fundamental ML concepts, model training and evaluation, with scope for further practical development.

Rating explanation:

- A – Can code independently.
- B – Can code under supervision.
- C – Have little or no understanding.

My strongest area is backend engineering and integrating AI capabilities into applications. I am actively improving my understanding of machine learning, deep learning and AI security.

---

2. Key Architectural Components to Create an LLM-Based Chatbot

Introduction

An LLM-based chatbot is an application that accepts user queries, processes the information, communicates with a Large Language Model, and generates relevant responses.

I would design the chatbot using a modular architecture to ensure scalability, security, maintainability and reliability.

High-Level Architecture

          USER
            |
            v
       Frontend UI
            |
            v
       API Gateway
            |
            v
    Authentication Layer
            |
            v
      Chatbot Backend
            |
       +----+----+
       |         |
       v         v
 Conversation  Prompt
   Manager    Management
       |         |
       +----+----+
            |
            v
      Retrieval Layer
            |
       +----+----+
       |         |
       v         v
  Vector DB   External APIs
       |         |
       +----+----+
            |
            v
       LLM Provider
   (OpenAI / Claude)
            |
            v
    Response Validation
            |
            v
       User Response

Major Components

1. Frontend Layer

Provides an interface where users can enter queries and receive chatbot responses.

It can be developed using React or another frontend framework.

2. API Gateway

Acts as the entry point for client requests.

It handles request routing, rate limiting, API validation and communication with backend services.

3. Authentication and Authorization

Ensures that only authorized users can access the chatbot.

JWT authentication and role-based access control can be used to protect APIs and user data.

4. Chatbot Backend

The backend manages the complete conversation lifecycle.

I would use Python with FastAPI or Django REST Framework to handle requests, manage sessions and coordinate the other components.

5. Prompt Management

Responsible for constructing prompts using user queries, system instructions and conversation context.

It helps maintain consistent responses and reduces irrelevant outputs.

6. Retrieval-Augmented Generation (RAG)

RAG allows the chatbot to retrieve relevant information from external documents or knowledge bases before generating a response.

The retrieved information is passed to the LLM as additional context.

7. Vector Database

Stores document embeddings and enables semantic similarity searches.

It helps retrieve relevant information based on the meaning of a query rather than exact keyword matching.

8. LLM Integration

The chatbot communicates with an LLM provider such as OpenAI or Anthropic Claude.

The model processes the prompt and generates a response.

9. Response Validation and Security

The generated response should be checked for sensitive information, unsafe content and policy violations.

I would also implement input validation, prompt-injection protection, output filtering and audit logging.

10. Monitoring and Logging

Monitor API performance, token consumption, response latency, errors and unusual user activity.

End-to-End Workflow

1. A user submits a query through the frontend.
2. The API gateway validates and forwards the request.
3. Authentication verifies the user's identity and permissions.
4. The backend retrieves relevant conversation history.
5. The retrieval layer searches the vector database if external knowledge is required.
6. The backend constructs a prompt using the user query and retrieved context.
7. The LLM generates a response.
8. The response passes through validation and security checks.
9. The final response is returned to the user.
10. Relevant logs and metrics are stored for monitoring.

Security Considerations

For an AI Security Engineer, I consider the following particularly important:

- Preventing prompt injection attacks.
- Protecting API keys and sensitive credentials.
- Implementing authentication and authorization.
- Preventing sensitive data leakage.
- Validating user inputs and model outputs.
- Applying rate limiting and abuse detection.
- Maintaining audit logs for security monitoring.

---

3. Vector Databases – Explanation and Selection

What is a Vector Database?

A vector database is a specialized database designed to store and search high-dimensional numerical representations called vectors or embeddings.

Embeddings represent the semantic meaning of text, images or other data in numerical form.

Traditional databases generally search using exact values, keywords or structured conditions.

Vector databases support similarity searches, allowing applications to identify information that is conceptually similar even when the exact words are different.

How Does It Work?

Step 1: Data Ingestion

Documents or other information are collected from different sources.

Step 2: Chunking

Large documents are divided into smaller meaningful sections.

Step 3: Embedding Generation

An embedding model converts each document chunk into a numerical vector.

Step 4: Vector Storage

The vectors, original text and associated metadata are stored in the vector database.

Step 5: Query Embedding

When a user submits a query, the same embedding model converts it into a vector.

Step 6: Similarity Search

The database searches for vectors closest to the query vector using techniques such as cosine similarity.

Step 7: Retrieval

The most relevant documents are retrieved and supplied to the LLM as context.

Vector Database Comparison

Database| Advantages| Suitable Use Case
Pinecone| Managed infrastructure and scalability| Cloud-based applications
ChromaDB| Simple setup and developer-friendly| Prototyping and smaller applications
FAISS| Efficient similarity search| Local vector search
Qdrant| Filtering, performance and vector search capabilities| Production AI applications
pgvector| Vector search integrated with PostgreSQL| Applications already using PostgreSQL

My Selection: pgvector

For a hypothetical application that already uses PostgreSQL, I would initially choose pgvector.

Reasons:

1. It integrates vector search directly into PostgreSQL.
2. It supports similarity searches using vector distance operators.
3. It allows structured SQL queries alongside vector search.
4. It reduces the need to maintain a separate database.
5. It supports indexing techniques such as HNSW for efficient similarity search.

Example Use Case

Suppose I am developing an internal company knowledge chatbot.

The application contains thousands of documents related to technical documentation, employee policies and project information.

When an employee asks:

"What is the process for requesting project access?"

The application converts the query into an embedding, searches the vector database and retrieves relevant documentation.

The retrieved content is passed to the LLM, which generates an answer based on the available company information.

This approach improves response relevance and reduces hallucinations by grounding the model's responses in retrieved information.

Conclusion

Vector databases are important components of modern AI applications, especially RAG-based systems.

My preference would be pgvector for applications already using PostgreSQL, while Qdrant would be a strong alternative when a dedicated vector-search service is required.

---

Problem Statement 3 – Project Experience

1. Project I Am Most Proud Of

Project: Clinic and Laboratory Management System – Backend Services

This project involved developing backend services for a healthcare technology platform that connects clinics and laboratories.

My contribution included developing REST APIs, implementing database operations, managing notification workflows and integrating different backend services.

I worked with Python, Django, Django REST Framework, PostgreSQL, AWS S3 and microservice-based architecture.

Project Link: [Insert an approved GitHub repository, portfolio link or sanitized project demonstration.]

Note: If the project belongs to your previous employer and the source code is confidential, I can provide a sanitized demonstration or explain the architecture during the technical interview.

2. Why Was This Project Challenging?

1. Complex Business Workflows: Implementing clinic and laboratory workflows required handling multiple user roles, validations, relationships and business rules while maintaining data consistency.

2. Microservice Communication: Integrating different backend services and implementing notification workflows required careful API design, error handling and reliable communication between services.

3. Database and Performance Optimization: Managing large amounts of application data, optimizing queries, implementing filtering and searching, and ensuring reliable API responses required debugging and performance improvements.

Final Thoughts

Working on real-world backend applications has strengthened my understanding of software architecture, API development, database management and system integration.

I am particularly interested in applying these skills to AI-powered applications and learning how to build secure, reliable and scalable AI systems.

I look forward to expanding my knowledge of LLM security, prompt injection prevention, RAG architecture and AI threat detection as part of this opportunity.

Thank you for considering my application.

Sanika Nagare
