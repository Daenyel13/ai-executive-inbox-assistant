# AI Executive Email Inbox Assistant

AI-powered email management with intelligent classification, priority scoring, automated labeling, and human-reviewed reply drafting.

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 📌 Project Overview

An intelligent email automation system designed to help executives and business professionals manage their inboxes more efficiently using AI and workflow automation.

## 🎯 Business Problem

Manually reviewing, categorizing, prioritizing, and responding to emails consumes valuable time. Important communications can become buried beneath routine messages.

## 💡 Solution

This workflow automatically analyzes incoming emails, determines their category and priority, applies appropriate Gmail labels, and generates reply drafts when necessary.

Users retain full control over outgoing communications because replies are saved as drafts rather than automatically sent.

---

## ⚙️ Key Features

- Automated incoming email monitoring
- AI-powered classification across 11 email categories
- Priority scoring from 1–10
- Structured JSON responses
- AI response validation
- Manual review routing
- Dynamic Gmail label resolution
- Automated email labeling
- Duplicate draft prevention
- Context-aware reply drafting
- Processed email tracking

---

## 🏗️ Workflow Architecture

```mermaid
flowchart TD
    A[Incoming Email] --> B[Retrieve Full Email]
    B --> C[AI Email Analysis]
    C --> D[Validate AI Response]
    D --> E{Validation Successful?}
    E -->|No| F[Flag for Manual Review]
    E -->|Yes| G{Manual Review Required?}
    G -->|Yes| F
    G -->|No| H[Retrieve Gmail Labels]
    H --> I[Resolve Label IDs]
    I --> J{Labels Resolved?}
    J -->|No| F
    J -->|Yes| K[Apply Gmail Labels]
    K --> L{Reply Draft Allowed?}
    L -->|No| P[Mark as Processed]
    L -->|Yes| M[Check Existing Drafts]
    M --> N{Duplicate Draft?}
    N -->|Yes| P
    N -->|No| O[Create AI Reply Draft]
    O --> P
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow orchestration |
| Google Gemini | AI analysis and reply generation |
| Gmail API | Email management |
| JavaScript | Validation and processing |
| JSON | Structured data exchange |

---

## 📈 Business Benefits

- Reduce repetitive administrative tasks
- Improve visibility of important emails
- Maintain consistent inbox organization
- Reduce duplicate reply drafts
- Assist with email response preparation
- Maintain human oversight

---

## 🔒 Security & Reliability

- AI response validation
- Manual review fallback
- Duplicate draft checks
- Human review before sending replies

Production credentials, private email data, and proprietary implementation files are excluded from this public repository.

---

## 📸 Workflow Screenshot

![AI Executive Email Inbox Assistant](workflow-overview.png)

The implemented n8n workflow includes AI-powered email analysis,
response validation, conditional routing, automated Gmail labeling,
and duplicate draft checks.

## 🎬 Video Demonstration

Watch the AI Executive Email Inbox Assistant in action,
demonstrating automated email classification, intelligent
prioritization, Gmail labeling, and AI-generated reply drafts.

[![Watch the Demo](https://img.youtube.com/vi/wObFQX0nmq0/maxresdefault.jpg)](https://youtu.be/wObFQX0nmq0)

[▶ Watch the full demonstration on YouTube](https://youtu.be/wObFQX0nmq0)

## 🧪 Testing & Validation

The workflow has undergone initial functional testing using
fictional business emails to evaluate its core capabilities.

- Automated incoming email detection
- AI-powered classification and priority scoring
- Automated Gmail label assignment
- Context-aware reply draft generation
- Human-in-the-loop email review

The video demonstration showcases actual workflow outputs
using fictional test data.

Further reliability, security, and edge-case testing is planned.
---

## 📋 Project Status

**Status:** Functional Prototype — Demonstration Available

- Core workflow implemented
- Gmail and Gemini integration operational
- Initial functional testing completed
- Public video demonstration available
- Original implementation maintained privately

---

## 👨‍💻 Author

**Justine Daniel Cabawatan**

AI & Workflow Automation Specialist

Open to remote employment and freelance automation opportunities.
