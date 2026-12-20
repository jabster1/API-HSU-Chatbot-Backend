
# HSU AI Chatbot – Backend API

## Overview

A conversational AI backend developed for a Hardin-Simmons University chatbot project, integrating local large language model inference, RESTful APIs, and database operations.

The project explores how locally hosted language models can support conversational applications while providing backend infrastructure for conversation management and user feedback.

## Key Features

- Local LLM inference using GPT4All.
- RESTful API development with Flask.
- JSON-based request and response handling.
- MongoDB database integration.
- Chat session storage and retrieval.
- User feedback data management.
- Frequently asked question and resource usage tracking.
- HTML and JavaScript demonstration interface.

## System Architecture

The system consists of three primary components:

1. **Frontend:** A lightweight conversational interface for submitting user queries and displaying generated responses.
2. **Inference API:** A Flask backend that processes requests and generates responses using the Orca Mini 3B language model.
3. **Database Layer:** MongoDB utility functions and experimental API endpoints supporting conversation history, user records, and resource tracking.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Backend application development |
| Flask | REST API framework |
| GPT4All | Local language model inference |
| Orca Mini 3B | Text generation |
| MongoDB | Document-based data persistence |
| PyMongo | Database connectivity |
| JavaScript | Frontend communication |
| HTML | Demonstration interface |

## Repository Structure

```text
API-HSU-Chatbot-Backend/
├── app.py
├── database_test.py
├── test_api.py
├── flask_front.html
├── installs.txt
└── structure.txt
```

## Getting Started

Clone the repository and install the core dependencies:

```bash
git clone https://github.com/jabster1/API-HSU-Chatbot-Backend.git
cd API-HSU-Chatbot-Backend

pip install flask flask-cors gpt4all pymongo
```

Move `flask_front.html` into a directory named `templates` for Flask template rendering.

Start the local chatbot server:

```bash
python app.py
```

## Future Improvements

- Retrieval-augmented generation using university resources.
- Authentication and authorization.
- Environment-based configuration and credential management.
- Automated API testing.
- Conversation context management.
- Containerized deployment.
- Modular integration of inference and database services.

## Project Status

Academic prototype developed to explore conversational AI, backend architecture, and database integration.
