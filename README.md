# Task Management API

A simple REST API built with Python and FastAPI for managing tasks.

## Features

- Create a task
- Get all tasks
- Get a single task
- Update a task
- Delete a task
- 404 error handling
- Automatic Swagger API documentation

## Technologies

- Python
- FastAPI
- Uvicorn
- Pydantic

## How to Run

Activate the virtual environment:

venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Run the server:

uvicorn main:app --reload

Open Swagger documentation:

http://127.0.0.1:8000/docs

## API Endpoints

GET /

GET /tasks

POST /tasks

GET /tasks/{task_id}

PUT /tasks/{task_id}

DELETE /tasks/{task_id}

## Testing

The API was tested using FastAPI Swagger UI.
