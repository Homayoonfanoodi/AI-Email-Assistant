# AI Email Assistant

An AI-powered email management and response automation system built with **n8n**, **Ollama**, and **Google Sheets**.

This project automates email analysis, classification, priority detection, and reply generation while keeping human approval in the loop before any response is sent.

## Project Overview

AI Email Assistant helps businesses manage incoming emails more efficiently by using a locally running Large Language Model (LLM) to analyze messages and generate professional reply suggestions.

Instead of manually reviewing every email, the workflow automatically processes incoming messages and prepares drafts for human review.

## Key Features

- **Automatic Email Detection:** Receives new emails through Gmail Trigger.
- **AI Email Classification:** Categorizes emails into Sales, Support, or General.
- **Priority Detection:** Assigns High, Medium, or Low priority.
- **AI Reply Generation:** Creates professional and context-aware reply suggestions.
- **Google Sheets Integration:** Stores email details and AI analysis results.
- **Gmail Draft Creation:** Creates reply drafts automatically.
- **Human-in-the-Loop Approval:** No AI-generated email is sent automatically. A human reviews and manually sends the draft.

## Workflow Architecture

Gmail Trigger → Edit Fields → HTTP Request (Ollama) → Code (JavaScript) → Google Sheets → Gmail Draft

## Technology Stack

- **n8n:** Workflow automation
- **Ollama:** Local AI model execution
- **Llama 3.2:** Email analysis and reply generation
- **JavaScript:** Data processing and JSON parsing
- **Gmail API:** Email retrieval and draft creation
- **Google Sheets:** Data storage and tracking

## Data Stored

The workflow stores the following information in Google Sheets:

- Email sender
- Email subject
- Email body
- AI-generated category
- Priority level
- Suggested reply
- Received timestamp
- Review status

## Business Value

This automation helps businesses:

- Reduce manual email processing time.
- Identify important customer messages faster.
- Improve response consistency.
- Organize incoming email requests.
- Maintain human control over outgoing communication.

## Privacy and Security

The AI analysis runs locally using Ollama and Llama 3.2.

Email retrieval, Google Sheets storage, and Gmail draft creation use connected Google services.

AI-generated responses are saved as drafts and are not sent automatically.

## Project Status

**Completed and tested successfully.**
