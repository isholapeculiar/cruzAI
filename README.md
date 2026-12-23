# cruzAI

**An AI-powered personal assistant for research, productivity, and creativity.**

cruzAI is a web-based AI assistant designed to help users find information, explore ideas, understand complex topics, and generate or edit images.

## Features

- **AI Conversations:** Ask questions and receive AI-generated responses powered by Cloudflare Workers AI.
- **Web Search:** Retrieve information from the internet using Tavily.
- **Research and Sources:** Present search results with source references and links.
- **Conversation History:** Save, search, rename, reopen, and delete conversations.
- **Image Generation:** Generate images using Cloudflare's image-generation models.
- **Image Editing:** Upload and edit images.
- **Image Understanding:** Upload images for AI-assisted analysis.
- **Social Media Specialist:** Get assistance with social-media-related tasks.
- **User Accounts:** Registration, login, and account-specific conversations.
- **Subscription Management:** Free, Starter, and Pro plans with usage limits.
- **Administrator Dashboard:** Manage accounts and monitor usage.
- **Payment Integration:** Paystack integration paths for subscription payments.
- **Responsive Interface:** A web interface designed for desktop and mobile browsers.

## Technology Stack

- Python
- FastAPI
- HTML, CSS, and JavaScript
- SQLite
- Cloudflare Workers AI
- Tavily Search API
- Paystack payment integration

## Project Structure

```text
cruzAI/
├── cruzAI.py
├── website/
│   ├── index.html
│   └── logo.png
├── .env.example
├── README.md
├── README_FIRST.txt
├── CHANGELOG_1.3.1.txt
└── LOCAL_TEST_REPORT.txt
```

## Local Setup

1. Install Python and the required project dependencies.
2. Clone this repository.
3. Configure your environment variables using `.env.example` as a reference.
4. Start the FastAPI application:

```bash
python -m uvicorn cruzAI:app --host 127.0.0.1 --port 8001
```

5. Open the following address in your browser:

```text
http://127.0.0.1:8001
```

Keep your environment credentials private. Never upload your actual `.env` file or API keys to GitHub.

## Current Development Status

cruzAI is an actively developed project. Version 1.3.1 includes improvements to search quality, account management, usage monitoring, subscription handling, and security controls.

The current release is intended for **local testing and demonstration**, not unrestricted public deployment.

Real Paystack transactions, recurring billing, and live webhook delivery have not been fully tested. Additional production security, deployment, and infrastructure work is required before public launch.

## Acknowledgements

Built as an independent software development project, with the goal of making AI-powered research and productivity tools more accessible.

---

**Project:** cruzAI  
**Version:** 1.3.1
