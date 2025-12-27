# FastAPI Docker Example

This is a basic FastAPI application demonstrating how to containerize a project using Docker. The app dependencies are managed with [uv](https://lithic.tech/uv/), and a `Dockerfile` is used to build and run the application.

## Features

- Simple FastAPI app
- Dependencies managed with `uv`
- Dockerfile for easy containerization

## Getting Started

### 1. Install Dependencies

Make sure uv install:

```bash
pip install uv
```

Test the initial app in virtual environment:

```bash
uv install
```

### 2. Build Docker Image

```bash
docker build -t fastapi-docker-example .
```

### 3. Run the Container

```bash
docker run -p 8000:8000 fastapi-docker-example
```

To run in the background:

```bash
docker run -d -p 8000:8000 fastapi-docker-example
```

## Project Structure

```
.
├── app/
│   └── main.py
├── Dockerfile
└── README.md
```
