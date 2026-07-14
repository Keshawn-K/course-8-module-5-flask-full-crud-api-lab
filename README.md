# Flask Full CRUD API

## Overview

This project is a simple RESTful API built with Flask that manages events using an in-memory list.

## Routes

### POST /events

Creates a new event.

Request

```json
{
    "title": "Hackathon"
}
```

Response

```json
{
    "id": 3,
    "title": "Hackathon"
}
```

Status Code

- 201 Created

---

### PATCH /events/<id>

Updates an event title.

Request

```json
{
    "title": "Hackathon 2025"
}
```

Response

```json
{
    "id": 1,
    "title": "Hackathon 2025"
}
```

Status Code

- 200 OK

---

### DELETE /events/<id>

Deletes an event.

Response

```json
{
    "message": "Event deleted successfully"
}
```

Status Code

- 200 OK

If the event is not found:

```json
{
    "error": "Event not found"
}
```

Status Code

- 404 Not Found