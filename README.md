# Back-End Development Songs

A Python/Flask REST API template for the IBM Coursera back-end development project. It uses MongoDB to store a collection of songs and provides endpoints for health checks and CRUD operations.

## Requirements

- Python 3.9+
- MongoDB
- MongoDB connection environment variables

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Set the MongoDB connection variables:

```bash
export MONGODB_SERVICE=localhost:27017
# Optional authentication:
export MONGODB_USERNAME=<username>
export MONGODB_PASSWORD=<password>
```

Start the API:

```bash
python app.py
```

The server runs at `http://localhost:8080`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Check API status |
| `GET` | `/count` | Get the number of songs |
| `GET` | `/song` | List all songs |
| `GET` | `/song/<id>` | Get a song by numeric ID |
| `POST` | `/song` | Create a song |
| `PUT` | `/song/<id>` | Update a song |

## Tests

```bash
pytest
```

This project is based on the IBM Coursera coding project template.