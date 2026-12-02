
# AI News Aggregator & Publisher

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)
![Blogger](https://img.shields.io/badge/Blogger-API-FF5722)
![REST API](https://img.shields.io/badge/REST-API-009688)

## Project Overview

An AI-powered news aggregation and publishing system built with n8n, Google Gemini, JavaScript, and REST APIs.

The system automatically retrieves news from external sources, processes the retrieved information using a Large Language Model (LLM), generates structured article content, and publishes articles directly to Google Blogger.

The project demonstrates the integration of artificial intelligence, workflow automation, external APIs, structured data processing, and automated content publishing.

## Key Features

- Automated news retrieval using the NewsData.io API.
- AI-powered article generation using Google Gemini.
- Scheduled workflow execution every two days.
- Structured JSON output processing.
- JavaScript-based content extraction and validation.
- Automatic article publishing through the Google Blogger API.
- OAuth-based authentication for Blogger integration.
- Configurable news categories and languages.
- Modular and extensible workflow architecture.

## System Architecture

```mermaid
flowchart LR
    A[Schedule Trigger] --> B[NewsData.io API]
    B --> C[Google Gemini]
    C --> D[JavaScript Processing]
    D --> E[Google Blogger API]
    E --> F[Published Article]
```

## Project Demonstration

### 1. Workflow Architecture

The automated pipeline integrates scheduled execution, news API retrieval, AI-powered content generation, JavaScript processing, Blogger publishing, and Telegram notifications.

![Workflow Architecture](https://github.com/user-attachments/assets/78c2501c-5d07-4eca-a9f1-8e540dc71afa)

### 2. Automated Blogger Publishing

Generated news articles are automatically published through the Google Blogger API.

![Blogger Publishing](https://github.com/user-attachments/assets/f69a9a68-492c-4db1-9592-d9cde039cf2d)

### 3. Telegram Notifications

The workflow sends automated notifications to Telegram following the publishing process.

![Telegram Notifications](https://github.com/user-attachments/assets/ecb017dc-941a-47a7-81c4-f6e9c3940a7d)





## Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Google Gemini | AI-powered content generation |
| JavaScript | Data transformation and validation |
| NewsData.io | External news retrieval |
| Google Blogger API | Automated article publishing |
| REST APIs | Communication between external services |
| OAuth 2.0 | Blogger authentication |
| JSON | Structured data exchange |

## Workflow Architecture

### 01 — Scheduled Execution

The Schedule Trigger initiates the automation every two days, eliminating the need for manual workflow execution.

### 02 — News Retrieval

An HTTP Request node retrieves news data from the NewsData.io API.

Configurable parameters include:

- News category
- Article language
- Number of retrieved articles

### 03 — AI Content Generation

Google Gemini processes the retrieved news information and generates structured article content containing:

- Article title
- Article content

### 04 — Data Processing and Validation

A custom JavaScript node processes the AI-generated response before publishing.

The processing logic includes:

- Extraction of model-generated content.
- Removal of Markdown code fences.
- JSON extraction and parsing.
- Validation of required title and content fields.
- Error handling for invalid or incomplete model responses.
- Preparation of structured publishing data.

### 05 — Automated Publishing

The processed article is submitted to the Google Blogger API through an authenticated HTTP POST request.

The workflow publishes the generated title and article content directly to the configured Blogger website.

## Repository Structure

```text
AI-bloger/
├── My workflow (3).json
├── bloger n8n.txt
└── README.md
```

## Installation and Configuration

### Prerequisites

- A running n8n instance.
- A NewsData.io API account.
- Google Gemini API credentials.
- A Google Blogger account.
- Google OAuth 2.0 credentials.

### Setup Instructions

1. Clone or download this repository.
2. Open your n8n instance.
3. Import the provided workflow JSON file.
4. Configure your NewsData.io credentials.
5. Configure your Google Gemini credentials and select a supported model.
6. Configure Google Blogger OAuth 2.0 authentication.
7. Replace the Blogger blog ID with your own.
8. Configure the desired execution schedule.
9. Execute the workflow manually to verify its functionality.
10. Publish or activate the workflow for scheduled execution.

## Security Configuration

Before deploying the workflow:

- Store API keys in n8n credentials rather than directly in workflow parameters.
- Never commit authentication tokens or API keys to GitHub.
- Configure OAuth permissions according to the required API operations.
- Review exported workflow files for sensitive information before sharing them publicly.

## Potential Use Cases

- Automated technology news websites.
- Industry-specific news aggregation.
- Educational content publishing.
- AI-assisted digital media workflows.
- Automated blog management.
- Scheduled content marketing.

## Future Improvements

- Integration with additional news providers.
- Redis-based article deduplication.
- Telegram and social media publishing.
- Source attribution and fact-checking.
- Automated image generation.
- Human approval before publication.
- Centralized logging and monitoring.
- Retry mechanisms for failed API requests.
- Database integration for publication history.

## Engineering Skills Demonstrated

- AI and LLM integration
- Workflow automation
- REST API integration
- JavaScript programming
- JSON data processing
- OAuth authentication
- Scheduled task orchestration
- Automated content publishing
- System integration

## Author

**Yaser Raslan**

Mechatronics Engineer | AI Automation Developer

- GitHub: https://github.com/yasoking
- LinkedIn: https://www.linkedin.com/in/yaso-raslan-b913b6255/

## Project Status

Functional automation prototype developed to demonstrate AI-powered news processing and automated content publishing.
