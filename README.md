# cruzAI

**An AI-powered personal assistant for research, productivity, and creative tasks.**

cruzAI is a web application that combines AI conversations, web search, source-backed research, image tools, and account-based usage management in one interface. This repository contains the application source code and supporting documentation.

## Features

- AI conversations powered by Cloudflare Workers AI.
- Web search using Tavily, with source links in search-assisted responses.
- Conversation history, including search, rename, reopen, and delete.
- Image upload and AI-assisted image understanding.
- Image generation and editing through configured Cloudflare models.
- Social Media Specialist assistance.
- User registration, login, and account-specific data.
- Free, Starter, and Pro plan limits and subscription-management flows.
- Administrator tools for account and usage review.
- Paystack integration code for payment and subscription workflows.
- Responsive browser-based interface.

## Technology

- Python and FastAPI
- HTML, CSS, and JavaScript
- SQLite
- Cloudflare Workers AI
- Tavily Search API
- Paystack integration

## Repository contents

```text
cruzAI/
├── cruzAI.py
├── website/
│   ├── index.html
│   └── logo.png  # Add the project logo asset here if it is not included
├── .env.example
├── requirements.txt
├── README.md
├── README_FIRST.txt
├── CHANGELOG_1.3.1.txt
└── LOCAL_TEST_REPORT.txt
```

## Using the application

When a public deployment is available, visitors will access cruzAI through its published website address. **A public GitHub repository is the source-code location; it is not itself a hosted instance of the application.** A public website URL will be added here after deployment.

## Run from source (local development)

These instructions are for developers who want to run the source code on their own computer. They do not describe the public website address.

1. Install a supported Python version.
2. Clone this repository and open its project directory.
3. Create a virtual environment if desired, then install the listed dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and configure the required service credentials in the local `.env` file. Keep the real `.env` file out of version control.
5. Start the development server from the project root:

   ```bash
   python -m uvicorn cruzAI:app --host 127.0.0.1 --port 8001
   ```

6. Open `http://127.0.0.1:8001` in a browser on the same computer.

The local address above is only for local development. It is not the public deployment URL.

## Configuration and security

The application uses environment variables for service credentials and deployment settings. Each developer or deployment operator must provide their own valid credentials through a private environment configuration. **Do not commit `.env` files, API keys, webhook secrets, passwords, database files containing user information, or other private credentials to this repository.** The `.env.example` file is a configuration template and does not contain the operator's private credentials.

## Development status and testing

This repository contains version 1.3.1, a local-testing release. Automated checks documented in `LOCAL_TEST_REPORT.txt` include Python syntax compilation, frontend JavaScript syntax validation, and isolated tests of selected account, usage, subscription, and security behaviours. The report also describes checks that were not performed.

This release has **not** been certified or fully tested for unrestricted public production use. Real Paystack transactions, recurring charges, and live webhook delivery were not tested. Production deployment still requires the security, infrastructure, backup, monitoring, email-verification, password-recovery, and concurrency work described in `LOCAL_TEST_REPORT.txt`. Review that report before deploying.

## Project documents

- `README_FIRST.txt` — local update and testing instructions for the supplied release.
- `CHANGELOG_1.3.1.txt` — changes included in version 1.3.1.
- `LOCAL_TEST_REPORT.txt` — verification scope, results, and remaining limitations.
- `requirements.txt` — direct third-party Python dependencies imported by the backend.

## Project

**Name:** cruzAI  
**Version:** 1.3.1
