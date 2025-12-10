# AI Resume Parser & Applicant Tracker

**n8n workflow that automatically processes job application emails, extracts resume data using GPT-4, and organizes applicants in Airtable.**

![n8n](https://img.shields.io/badge/n8n-workflow-orange) ![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-blue) ![Airtable](https://img.shields.io/badge/Airtable-database-green) ![Gmail](https://img.shields.io/badge/Gmail-trigger-red) ![Google Drive](https://img.shields.io/badge/Google%20Drive-storage-yellow)

![n8n Workflow](screenshots/n8n_workflow.png)

## Overview

An automated recruitment pipeline that:
1. Monitors Gmail for incoming job applications (e.g., from Craigslist)
2. Checks for duplicate applicants in Airtable
3. Saves resume attachments to Google Drive
4. Extracts text from PDF and DOCX resumes
5. Uses GPT-4 to parse and structure resume content
6. Creates organized applicant records in Airtable

## Features

- **Email Trigger** — Polls Gmail hourly for new applications from specified sources
- **Duplicate Detection** — Checks Airtable before processing to avoid duplicate entries
- **Multi-Format Support** — Handles both PDF and DOCX resume attachments
- **AI-Powered Extraction** — GPT-4 extracts contact info, work history, and highlights
- **Structured Output** — Parsed data stored in Airtable with consistent schema
- **Resume Storage** — Original files saved to Google Drive with public links

## Airtable Database

![Airtable View](screenshots/airtable.png)

## Workflow Execution

![Execution View](screenshots/execution.png)

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Gmail Inbox   │────▶│   n8n Workflow   │────▶│    Airtable     │
│   (Trigger)     │     │                  │     │  (Applicants)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  Google Drive   │   │   PDF/DOCX      │   │   OpenAI GPT-4  │
│  (Resume Store) │   │   Extraction    │   │   (AI Parser)   │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

### Flow

1. **Gmail Trigger** polls for new emails from job posting sources
2. **Duplicate Check** queries Airtable by applicant name
3. **Attachment Check** routes emails with/without resumes
4. **Google Drive** saves resume file and generates public link
5. **File Extraction** converts PDF/DOCX to plain text
6. **GPT-4 Parser** extracts structured data:
   - Email address
   - Phone number
   - Work experience with responsibilities
   - Key highlights and qualifications
7. **Airtable** creates applicant record with all extracted data

## Extracted Data Schema

| Field | Description |
|-------|-------------|
| Name | Applicant name from email sender |
| Email | Email address (from resume or sender) |
| Phone Number | Extracted phone number |
| Work Experience | Parsed job history with responsibilities |
| Highlights | Key qualifications and achievements |
| Resume | Google Drive link to original file |
| Message | Email body text |
| Gmail ID | Original email ID for reference |

## Repository Structure

```
resume-parser-airtable/
├── README.md
├── n8n-workflow.json         # Sanitized n8n workflow export
├── data/
│   └── sample-applicant.json # Example parsed output
└── screenshots/
    ├── n8n_workflow.png      # Workflow overview
    ├── airtable.png          # Airtable applicant view
    └── execution.png         # Execution results
```

## Tech Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Orchestration | n8n | Workflow automation |
| Email | Gmail | Application intake trigger |
| Storage | Google Drive | Resume file storage |
| LLM | OpenAI GPT-4 | Resume parsing and extraction |
| Database | Airtable | Applicant tracking |
| File Processing | n8n Extract | PDF/DOCX text extraction |

## Setup

### 1. Import Workflow
Import `n8n-workflow.json` into your n8n instance.

### 2. Configure Credentials
Set up the following in n8n:
- **Gmail OAuth2** — For email trigger and retrieval
- **Google Drive OAuth2** — For resume storage
- **Airtable API Token** — For applicant database
- **OpenAI API Key** — For GPT-4 resume parsing

### 3. Configure Airtable
Create a base with these fields:
- `Name` (Single line text)
- `email` (Email)
- `Phone Number` (Phone)
- `Work Experience (Extracted)` (Long text)
- `Highlights` (Long text)
- `Resume` (URL)
- `Message` (Long text)
- `Gmail ID` (Single line text)
- `Full email html` (Long text)
- `Candidate` (Single select: Interview Request Sent, Rejected)

### 4. Configure Gmail Filter
Update the Gmail trigger filter to match your job posting source:
```
from:reply.craigslist.org
```

### 5. Configure Google Drive
Create a folder for resumes and update the folder ID in the workflow.

## Customization

### Different Email Sources
Modify the Gmail trigger filter:
```javascript
// LinkedIn applications
from:jobs-noreply@linkedin.com

// Indeed applications
from:indeed.com

// Direct applications
to:careers@yourcompany.com
```

### Custom Extraction Fields
Edit the GPT-4 prompt in the "Basic LLM Chain" node to extract additional fields like:
- Education history
- Skills and certifications
- Years of experience
- Salary expectations

## Security Notes

- All API keys and OAuth tokens are stored in n8n credentials (not in workflow JSON)
- The exported workflow file is sanitized with placeholder values
- Resume files are stored in Google Drive with controlled sharing
- Never commit real applicant data or PII

## License

MIT
