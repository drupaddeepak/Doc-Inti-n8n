# Intelligent Document Processing with n8n & Gemini AI

This repository contains a production-grade Intelligent Document Processing (IDP) workflow built for n8n. The system automatically ingests documents from Google Drive, analyzes and classifies them using Google Gemini, and routes extracted data to downstream systems such as Google Sheets, Notion, Telegram, and Email.

---

## Features

### 1. Automated Document Ingestion

* Watches a specific Google Drive folder for new files
* Downloads and extracts text automatically

### 2. AI-Powered Document Intelligence

Powered by Google Gemini (Flash):

* Document type classification (Invoice, Contract, Report, etc.)
* Priority detection (High, Medium, Low)
* Key entity extraction (dates, parties, monetary amounts)
* Sentiment and risk analysis
* Structured JSON output

### 3. Smart Routing Logic

* Financial documents → Logged into Google Sheets
* Contracts → Added as new pages to a Notion database
* High-priority items → Sent as instant Telegram alerts

### 4. Automated Executive Summary

* AI-generated human-readable summary
* Delivered via email to stakeholders

---

## Workflow Architecture

The workflow consists of four stages:

### 1. Ingestion

* Monitor Google Drive
* Download file
* Extract text

### 2. Intelligence

* Send extracted text to Gemini
* Parse structured JSON
* Validate extracted fields

### 3. Routing and Actions

Conditional branching based on:

* documentType
* priority

Actions include:

* Update Google Sheets
* Create Notion pages
* Push Telegram alerts

### 4. Notifications

* Merge all branches
* Generate executive summary
* Send email to stakeholders

---

## Prerequisites

You must configure the following services:

### Google Cloud Platform

* Drive API enabled
* Generative Language (Gemini / PaLM) API enabled
* API Key or OAuth2 credentials

### Google Sheets

* Spreadsheet prepared with required fields

### Notion

* Integration token
* Database shared with integration

### Telegram

* Bot token
* Chat ID

### SMTP

* SMTP server credentials for summary emails

---

## Configuration

After importing the workflow into n8n, update the following nodes:

| Node Name                | Field to Update  | Description                    |
| ------------------------ | ---------------- | ------------------------------ |
| Watch Uploads Folder     | Folder ID        | Google Drive folder to monitor |
| Workflow Config          | stakeholderEmail | Email to receive summaries     |
| Save Financial Data      | Document ID      | Google Sheet ID                |
| Save Contract to Notion  | Database ID      | Notion database ID             |
| Send High Priority Alert | Chat ID          | Telegram Chat ID               |

### Required Credentials in n8n

Ensure these credentials exist and are connected:

* Google Drive OAuth2
* Google Gemini (PaLM) API
* Google Sheets OAuth2
* Notion API
* Telegram API
* SMTP account

---

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open your n8n dashboard.
3. Import the file:

   ```
   Intelligent Document Processing (Vision & Routing Fixed).json
   ```
4. Re-select or update credentials as required.
5. Activate the workflow.

---

## Folder Structure

```
/
├── workflows/
│   └── Intelligent Document Processing (Vision & Routing Fixed).json
├── README.md
└── assets/
```

---

## Roadmap

* Add OCR fallback for low-quality scans
* Add Slack or Microsoft Teams integration
* Add database persistence (Postgres or MySQL)
* Add fine-tuned document taxonomy model

---
<img width="1781" height="536" alt="image" src="https://github.com/user-attachments/assets/9fe72b1b-0ab7-47eb-89a6-71a00644c9bb" />

