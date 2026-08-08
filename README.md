# Brand Guardian Compliance QA Pipeline

## Overview

Brand Guardian is an AI-powered compliance auditing pipeline for video content. The project takes a YouTube video URL, processes the video into usable intelligence, compares the content against a set of brand and regulatory rules, and produces a compliance report showing whether the video passes or fails.

The system is designed around a simple idea:

1. Ingest a video
2. Extract spoken words and visible text
3. Retrieve relevant rules from a knowledge base
4. Use an LLM to reason about violations
5. Return a structured compliance report

This project combines Python, FastAPI, LangGraph, Azure AI services, and Retrieval-Augmented Generation (RAG) to create an end-to-end compliance workflow.

---

## What this project solves

Modern video content often includes claims, promises, and promotional statements that may violate internal brand policy, advertising rules, or legal requirements. Manually reviewing every video is slow and inconsistent.

This pipeline helps automate that review by:

- downloading a YouTube video
- sending it to Azure Video Indexer for transcription and OCR
- storing policy documents in Azure AI Search
- retrieving the most relevant rules through vector search
- using Azure OpenAI to analyze transcript and OCR content against those rules
- generating a human-readable compliance report

---

## High-level architecture

The system follows a simple pipeline:

```text
User Input (video URL)
        ↓
   CLI or API layer
        ↓
  LangGraph workflow
        ↓
1. Indexer node
   - download video
   - upload to Azure Video Indexer
   - wait for processing
   - extract transcript + OCR
        ↓
2. Auditor node
   - retrieve relevant policy rules from Azure AI Search
   - send transcript + OCR to Azure OpenAI
   - generate compliance findings
        ↓
Final report + status
```

---

## Core technology stack

### 1. Python
Python is the main runtime for the entire project.

Why it was used:
- easy integration with AI and cloud SDKs
- strong support for async and structured APIs
- quick prototyping for agent-style workflows

The code is organized into Python modules under the backend package and uses modern Python typing and structured data models.

### 2. FastAPI
FastAPI powers the API layer.

Why it was used:
- very fast to build REST APIs
- automatic request validation with Pydantic
- automatic OpenAPI and Swagger documentation
- clean integration with Python services

How it is used here:
- exposes a POST endpoint at /audit to run a compliance review
- exposes a GET endpoint at /health for service checks
- validates the incoming request payload before running the workflow

### 3. Pydantic
Pydantic is used to define request and response schemas.

Why it was used:
- ensures strong validation of input payloads
- makes API contracts explicit
- helps prevent malformed requests and responses

How it is used here:
- AuditRequest validates that the client sends a video URL
- AuditResponse defines the structure returned to the client

### 4. LangGraph
LangGraph is used to orchestrate the workflow as a directed graph.

Why it was used:
- makes multi-step AI pipelines explicit and maintainable
- gives a visual and code-driven way to connect nodes
- allows each step to be run in sequence with shared state

How it is used here:
- the workflow has two main nodes: indexer and auditor
- state is passed through the graph between nodes
- each node updates shared state such as transcript, OCR text, results, and report

### 5. Azure OpenAI
Azure OpenAI is used as the reasoning engine.

Why it was used:
- provides powerful LLM capabilities with enterprise controls
- works well with structured prompt-based outputs
- can be used with retrieval-augmented generation

How it is used here:
- the auditor node sends the transcript and OCR text to the model
- the model is asked to evaluate the content against retrieved rules
- the output is parsed as structured JSON containing findings and a summary report

### 6. Azure AI Search
Azure AI Search is used as the knowledge base layer.

Why it was used:
- stores policy and compliance documents as searchable vectors
- enables semantic and similarity search over regulatory rules
- supports retrieval-augmented generation

How it is used here:
- policy PDFs are indexed into an Azure Search index
- the auditor node retrieves the most relevant content for the current video
- the retrieved documents become the grounding context for the LLM

### 7. Azure Video Indexer
Azure Video Indexer is used for video understanding.

Why it was used:
- handles speech-to-text and OCR from uploaded videos
- extracts metadata such as transcript and recognized text
- reduces the amount of custom media processing code needed

How it is used here:
- the workflow downloads a YouTube video locally
- the video is uploaded to Azure Video Indexer
- the service is polled until analysis completes
- the resulting transcript and OCR content are extracted and passed to the auditor

### 8. Azure Monitor / OpenTelemetry
Azure Monitor telemetry is enabled for observability.

Why it was used:
- helps monitor API usage and failures
- provides platform-level observability for production deployments
- makes it easier to debug issues in distributed services

How it is used here:
- telemetry is initialized when the API starts
- it captures request-level information and traces if configured

### 9. Azure Identity
Azure Identity is used to authenticate to Azure services securely.

Why it was used:
- supports managed identity and developer credential flows
- avoids hardcoding secrets in code

How it is used here:
- the VideoIndexerService uses DefaultAzureCredential to get an Azure access token

### 10. yt-dlp
yt-dlp is used to download videos from YouTube.

Why it was used:
- reliable and widely used for downloading video content
- works well for local processing pipelines

How it is used here:
- the indexer downloads the target YouTube video before sending it to Azure Video Indexer

### 11. Requests
Requests is used for HTTP calls to Azure services.

Why it was used:
- simple and reliable HTTP client for REST APIs
- used for Azure Video Indexer operations

How it is used here:
- posting the video file to Azure Video Indexer
- polling the processing status endpoint
- retrieving access tokens from Azure management APIs

### 12. Python-dotenv
Python-dotenv loads configuration from a local .env file.

Why it was used:
- keeps secrets and environment-specific configuration out of source code
- makes local development easier

How it is used here:
- environment variables such as Azure endpoint, API keys, and deployment names are loaded at startup

### 13. Streamlit
Streamlit is listed as a dependency but is not part of the current main workflow implementation.

Why it may be useful:
- it can be used later to create an interactive web UI
- it would make it easier for users to enter URLs and view audit results in a browser

In the current repository, the primary interface is the API and CLI runner rather than a browser UI.

---

## Project structure

```text
.
├── main.py                       # CLI-based runner for the workflow
├── pyproject.toml                # Python dependencies and project metadata
├── README.md                     # Project documentation
├── azure_functions/              # Azure Functions scaffold for future deployment
├── backend/
│   ├── Dockerfile                # Container build file for the backend service
│   ├── data/                     # Policy PDFs used for retrieval knowledge base
│   ├── scripts/
│   │   ├── explanation.txt       # Notes documenting the indexing process
│   │   └── index_documents.py    # Script to index PDF knowledge into Azure AI Search
│   └── src/
│       ├── api/
│       │   ├── server.py         # FastAPI application and API routes
│       │   └── telemetry.py      # Azure Monitor/OpenTelemetry setup
│       ├── graph/
│       │   ├── nodes.py          # LangGraph workflow nodes
│       │   ├── state.py          # Shared workflow state schema
│       │   └── workflow.py       # Graph construction and compilation
│       └── services/
│           └── video_indexer.py  # Azure Video Indexer integration service
```

---

## How the workflow works step by step

### Step 1: Start the application
You can start the workflow in two ways:

- run the CLI entry point with Python
- run the FastAPI server and call the API endpoint

The CLI entry point is in main.py.

### Step 2: Create the initial workflow state
The workflow begins with a state object containing:

- video_url
- video_id
- compliance_results
- errors

This state is passed through the graph as the execution context.

### Step 3: Indexer node runs
The indexer node performs the ingestion phase.

It does the following:

1. validates that the input is a YouTube URL
2. downloads the video locally with yt-dlp
3. uploads the video to Azure Video Indexer
4. waits until Azure Video Indexer finishes processing the content
5. extracts transcript, OCR text, and metadata

The extracted data is then returned as part of the updated workflow state.

### Step 4: Auditor node runs
Once the indexer has produced transcript and OCR text, the auditor node begins.

It performs the reasoning phase:

1. creates Azure OpenAI clients
2. creates an Azure AI Search vector store client
3. turns the transcript and OCR text into a search query
4. retrieves the most relevant policy documents from Azure AI Search
5. sends the user content and retrieved rules to the LLM
6. asks the LLM to return structured JSON containing violations, status, and a summary

### Step 5: Final report is produced
The graph returns a final state that contains:

- final_status: PASS or FAIL
- final_report: the narrative summary written by the model
- compliance_results: a list of violations with severity and description

This output is then displayed by the CLI or returned by the API.

---

## How the knowledge base is built

A separate indexing script loads policy PDFs from the backend/data folder and turns them into searchable vectors.

### Process

1. locate PDF documents in the data folder
2. load them using PyPDFLoader
3. split the documents into smaller chunks with RecursiveCharacterTextSplitter
4. generate embeddings with Azure OpenAI embeddings
5. send those embeddings to Azure AI Search

This creates a retrieval system that the auditor can query during the compliance analysis.

The purpose of this step is important: the LLM is not relying only on its general knowledge. It is grounding its answers in your own policy documents.

---

## API design

The FastAPI service is the main web interface for the project.

### Endpoint: POST /audit
Request body:

```json
{
  "video_url": "https://youtu.be/example"
}
```

Response example:

```json
{
  "session_id": "uuid",
  "video_id": "vid_abc12345",
  "status": "FAIL",
  "final_report": "The video contains several compliance concerns.",
  "compliance_results": []
}
```

### Endpoint: GET /health
Returns a simple health response to confirm the API is alive.

---

## Environment variables

The project expects a .env file with values such as:

```text
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_API_VERSION=
AZURE_OPENAI_CHAT_DEPLOYMENT=
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=
AZURE_SEARCH_ENDPOINT=
AZURE_SEARCH_API_KEY=
AZURE_SEARCH_INDEX_NAME=
AZURE_VI_ACCOUNT_ID=
AZURE_VI_LOCATION=
AZURE_SUBSCRIPTION_ID=
AZURE_RESOURCE_GROUP=
AZURE_VI_NAME=
APPLICATIONINSIGHTS_CONNECTION_STRING=
```

These values are required for:
- Azure OpenAI conversations
- Azure AI Search retrieval
- Azure Video Indexer ingestion
- telemetry export

---

## How to run the project locally

### Prerequisites

- Python 3.12 or newer
- an Azure account with the required services provisioned
- a valid .env file with all required values

### Install dependencies

Using uv:

```bash
uv sync
```

### Run the CLI workflow

```bash
uv run python main.py
```

This runs the full workflow end to end and prints a compliance report.

### Run the FastAPI API

```bash
uv run uvicorn backend.src.api.server:app --reload
```

Then open:

- http://localhost:8000/docs for Swagger UI
- http://localhost:8000/health for health checks

---

## How the project was built and how it moved forward

This project was built in a layered way rather than as a single giant script.

### Phase 1: define the problem
The first goal was to create an AI workflow that could review video content for compliance issues. The product idea was clear: take a video, understand its content, and evaluate it against policy rules.

### Phase 2: create the workflow skeleton
A graph-based workflow was introduced so that each major responsibility had its own stage:

- ingestion and indexing
- reasoning and auditing

This made the system easier to reason about and extend.

### Phase 3: connect ingestion services
The next step was to connect the system to external services:

- YouTube download
- Azure Video Indexer
- transcript and OCR extraction

This turned the prototype from an abstract concept into a working ingestion pipeline.

### Phase 4: add retrieval to ground the AI
The project then moved from a generic LLM workflow to a retrieval-powered workflow. Instead of relying only on model knowledge, it retrieved policy rules from Azure AI Search so the analysis would be specific to the company’s compliance standards.

### Phase 5: expose the workflow through an API
After the workflow worked in CLI form, the logic was wrapped in FastAPI so it could be used as a service by other applications or frontends.

### Phase 6: add observability
Telemetry was added so the service could be monitored in real environments. This is important because AI workflows can fail for reasons such as bad input, network issues, rate limits, or cloud service errors.

---

## Why this architecture was chosen

The architecture was chosen because it separates concerns clearly:

- ingestion is isolated in the video indexer service
- workflow orchestration lives in LangGraph
- knowledge retrieval lives in Azure AI Search
- the reasoning layer is Azure OpenAI
- the user-facing interface is FastAPI

This separation makes the project easier to debug, extend, and evolve.

---

## Current capabilities

The current implementation can:

- accept a video URL
- download the video
- upload it to Azure Video Indexer
- extract transcript and OCR text
- retrieve relevant policy documents from Azure AI Search
- use LLM reasoning to produce a compliance report
- return a structured result through the API

---

## Known limitations and future improvements

The project is functional, but there are still areas for improvement:

- the current workflow is focused on YouTube videos only
- the UI is not yet fully built out beyond the API and CLI
- more robust error handling can be added for transient Azure service issues
- more detailed citations and evidence linking could be added to each compliance finding
- streaming or asynchronous job processing could be introduced for larger workloads
- a frontend could be built with Streamlit or a modern web framework

---

## Summary

This repository is an end-to-end compliance QA pipeline for video content. It combines:

- Python for orchestration
- FastAPI for API exposure
- LangGraph for workflow execution
- Azure Video Indexer for media understanding
- Azure OpenAI for reasoning
- Azure AI Search for policy retrieval
- Azure Monitor for observability

The overall design is simple and powerful: convert video content into structured understanding, retrieve relevant policy context, and use AI to produce a compliance decision.
