
# AI-Based School Bus Alert Prioritization System

## Overview

This project is a Python-based backend system designed to prioritize school bus safety alerts.

The system receives alerts through a REST API, validates the incoming data, classifies the alert according to its urgency, assigns one of four priority levels, and places the alert into the corresponding priority queue.

The system also supports LLM-based alert classification using Qwen through the Groq API, along with a deterministic fallback mechanism when LLM inference is unavailable.

## Objective

The objective of this project is to help supervisors handle multiple school bus alerts efficiently by automatically identifying which alerts require attention first.

## Priority Levels

The system uses four priority levels:

- CRITICAL
- HIGH
- MEDIUM
- LOW

Example alert classifications:

- WRONG_BUS → CRITICAL
- NO_SCAN for a young child or imminent departure → CRITICAL
- Other NO_SCAN cases → HIGH
- ROUTE_DELAY / CONGESTION → MEDIUM
- EQUIPMENT issues → LOW

## System Architecture

```text
Incoming Alert
      ↓
    FastAPI
      ↓
Pydantic Validation
      ↓
Alert Classification
      ↓
Qwen LLM via Groq API
      ↓
Priority + Reason
      ↓
Priority Queue
      ↓
Highest-Priority Alert
````

If LLM inference is unavailable, the system uses deterministic fallback rules to continue processing alerts.

## Technologies Used

* Python
* FastAPI
* Qwen LLM
* Groq API
* Pydantic
* REST APIs
* JSON
* Priority Queues
* Pytest

## Project Structure

```text
bus-alert-system/
│
├── app/
│   ├── main.py
│   ├── config.py
│   │
│   ├── api/
│   │   └── alerts.py
│   │
│   ├── llm/
│   │   └── groq_client.py
│   │
│   ├── models/
│   │   └── alert.py
│   │
│   ├── queue/
│   │   └── priority_queue.py
│   │
│   └── services/
│       └── classifier.py
│
├── tests/
│   └── test_alerts.py
│
└── requirements.txt
```

## Main Components

### FastAPI

FastAPI provides the HTTP API used to receive and process school bus alerts.

### Pydantic

Pydantic models validate incoming alert data before it enters the processing pipeline.

### LLM Classification

The system can use Qwen through the Groq API to analyze an alert, determine its priority level, and generate a short human-readable reason.

### Fallback Classification

If the LLM service is unavailable or its response cannot be parsed, deterministic Python rules are used as a fallback to classify the alert.

### Priority Queue

Alerts are organized into four priority levels so that higher-priority alerts can be retrieved before lower-priority alerts.

### Logging

Alert processing and classification information can be logged for monitoring, debugging, and auditing.

## Example Alert

```json
{
  "type": "WRONG_BUS",
  "bus_id": 5,
  "student_age": 10,
  "minutes_since_expected": 2,
  "student_name": "Arjun"
}
```

Example classification:

```text
LEVEL: CRITICAL
REASON: The student is attempting to board the wrong bus, creating a safety risk.
```

## Running the Project

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Set the Groq API key as an environment variable:

```text
GROQ_API_KEY=your_api_key_here
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

The API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

## Testing

Tests are included in the `tests/` directory.

Run the tests using:

```bash
pytest
```

## Key Features

* REST API for receiving alerts
* Input validation
* AI-assisted alert prioritization
* Four-level priority classification
* Human-readable classification reasons
* Priority-based alert queues
* Deterministic fallback mechanism
* Error handling
* Logging
* Testing and debugging

## Future Improvements

* Supervisor dashboard
* Real-time notifications
* Batch alert processing
* Database persistence
* Authentication and authorization
* Monitoring and analytics
* Cloud deployment
* Load and performance testing

```


```

