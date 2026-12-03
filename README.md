# AI-Arabic-Letter-Generator

**AI-Powered Arabic Letter Generation & Management Workflow**

An automated workflow for generating, reviewing, approving, and delivering formal Arabic business letters using AI and workflow automation.

The system combines **n8n**, **Telegram Bot**, and **Google Gemini** to simplify the preparation of official correspondence. Users interact with a Telegram bot, provide the required information, review the AI-generated draft, request revisions if needed, and receive the final Word and PDF documents by email.

## Overview

Preparing formal business letters often involves repetitive data entry, document formatting, reviewing, and sending files manually.

This project automates that process through a conversational workflow. It keeps the user involved in reviewing and approving the generated content before creating and delivering the final documents.

## Key Features

- **Telegram Interaction:** Collects letter information through a conversational interface.
- **Session Management:** Maintains user progress and conversation state using n8n Data Tables.
- **AI Letter Generation:** Uses Google Gemini to generate formal Arabic letters.
- **Draft Review & Approval:** Allows users to review, approve, or request changes to generated drafts.
- **AI-Powered Revisions:** Updates the draft based on the user's feedback.
- **Document Generation:** Creates Word (DOCX) and PDF versions of approved letters.
- **Cloud Storage:** Uploads generated documents to Google Drive.
- **Email Delivery:** Sends both document formats as email attachments using Gmail.
- **Error Handling & Retry:** Includes separate handling for generation and email-delivery failures, with retry paths.

## Workflow Architecture

```mermaid
flowchart TD
    A["User"] --> B["Telegram Bot"]
    B --> C["n8n Workflow"]
    C --> D["Collect Letter Information"]
    D --> E["Session Management"]
    E --> F["Google Gemini"]
    F --> G["Generate Arabic Draft"]
    G --> H{"User Approval"}
    H -->|Request Changes| I["AI Revision"]
    I --> H
    H -->|Approve| J["Document Renderer"]
    J --> K["Generate DOCX"]
    K --> L["Convert to PDF"]
    L --> M["Google Drive"]
    M --> N["Gmail"]
    N --> O["Send DOCX & PDF"]
    O --> P["Telegram Confirmation"]
```

## How It Works

### 1. Information Collection
The user starts a conversation with the Telegram bot. The workflow collects the required information step by step:

- Recipient email address
- Letter subject
- Date
- Reference number
- Recipients
- Letter details and content

The workflow validates the email address and stores the collected information in an active session.

### 2. AI Letter Generation
Google Gemini (`gemini-3.1-flash-lite`) processes the provided information and generates a formal Arabic letter draft.

### 3. Review and Revision
The generated draft is sent to the user through Telegram.

The user can:
- Approve the draft.
- Request modifications.
- Cancel the process.

When modifications are requested, the AI Agent processes the user's instructions and generates a revised draft for another review.

### 4. Document Generation (nodes 35 and 36)
After approval, n8n sends the letter data to a custom document-rendering service.

Nodes **35 - Generate DOCX** and **36 - Generate PDF** do not create files inside n8n. They call a separate renderer service that is **hosted on [Render](https://render.com) and deployed from its own GitHub repository**:

The service provides two endpoints:

| Node | Endpoint | Function |
|---|---|---|
| 35 - Generate DOCX | `POST /generate` | Receives `date`, `refNumber`, `subject`, `recipients`, `body` as JSON and returns a Word (DOCX) document. |
| 36 - Generate PDF | `POST /convert` | Receives the Word document and returns it converted to PDF. |

Both nodes authenticate with an HTTP Header Auth credential and have a 120-second timeout, since a Render free instance sleeps when idle and the first request may be slow.

### 5. Storage and Email Delivery
The generated files are renamed using the letter's reference number and uploaded to Google Drive.

Gmail then sends both DOCX and PDF files to the recipient as attachments. Finally, the user receives a confirmation message through Telegram.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Telegram Bot API | User interaction |
| Google Gemini | Arabic letter generation and revision |
| Render | Hosting the rendering service |
| Google Drive | Document storage |
| Gmail | Email delivery |

## Project Structure

The solution consists of two main components:

```text
Project
│
├── n8n Workflow  (Generator_Letters.json)
│   ├── Telegram Trigger
│   ├── Input Collection
│   ├── Session Management
│   ├── AI Letter Generation
│   ├── Draft Review & Revision
│   ├── Document Generation
│   ├── Google Drive Upload
│   ├── Gmail Delivery
│   └── Error Handling & Retry
│
└── Document Rendering Service  (separate GitHub repository, hosted on Render)
    ├── /generate
    └── /convert
```

## Requirements

Before setting up the workflow, you need:

- An n8n instance.
- A Telegram bot created through BotFather.
- A Google Gemini API key.
- Google Drive and Gmail credentials connected to n8n.
- A deployed document-rendering service.
- The rendering service API authentication credentials.

