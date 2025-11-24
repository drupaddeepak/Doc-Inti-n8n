Intelligent Document Processing with n8n & Gemini AI

This repository contains a production-grade Intelligent Document Processing (IDP) workflow built for n8n.
The system automatically ingests documents from Google Drive, analyzes and classifies them using Google Gemini, and routes extracted data to downstream systems such as Google Sheets, Notion, Telegram, and Email.

Features
1. Automated Document Ingestion

Watches a specific Google Drive folder for new files

Downloads and extracts text automatically

2. AI-Powered Document Intelligence

Powered by Google Gemini (Flash):

Document Type Classification (Invoice, Contract, Report, etc.)

Priority Detection (High, Medium, Low)

Key Entity Extraction (dates, parties, monetary amounts)

Sentiment and Risk Analysis

Structured JSON output

3. Smart Routing Logic

Financial Documents → Logged into Google Sheets

Contracts → Added as new pages to a Notion database

High-priority items → Telegram instant alert

4. Automated Executive Summary

AI-generated human-readable summary

Delivered via email to stakeholders

Workflow Architecture

The workflow contains four stages:

1. Ingestion

Monitor Google Drive

Download file

Extract text

2. Intelligence

Send extracted text to Gemini

Parse structured JSON

Validate extracted fields

3. Routing & Actions

Conditional branching based on:

documentType

priority

Actions include:

Update Google Sheets

Create Notion pages

Push Telegram alerts

4. Notifications

Merge all branches

Generate executive summary

Send email to stakeholders

Prerequisites

You must configure the following services:

Google Cloud Platform

Drive API enabled

Generative Language (Gemini / PaLM) API enabled

API Key / OAuth2 credentials

Google Sheets

Spreadsheet prepared with required fields

Notion

Integration token

Database shared with integration

Telegram

Bot Token

Chat ID

SMTP

SMTP server credentials for summary emails

Configuration

After importing the workflow into n8n, update the following nodes:

Node Name	Field to Update	Description
Watch Uploads Folder	Folder ID	Google Drive folder to monitor
Workflow Config	stakeholderEmail	Email to receive summaries
Save Financial Data	Document ID	Your Google Sheet ID
Save Contract to Notion	Database ID	Your Notion DB ID
Send High Priority Alert	Chat ID	Telegram Chat ID
Required Credentials in n8n

Make sure these credentials exist and are connected:

Google Drive OAuth2

Google Gemini (PaLM) API

Google Sheets OAuth2

Notion API

Telegram API

SMTP Account

Installation & Setup

Clone the repo:

git clone https://github.com/<your-username>/<repo-name>.git


Open your n8n dashboard

Import:

Intelligent Document Processing (Vision & Routing Fixed).json


Re-select or update credentials if required

Activate the workflow

Folder Structure
/
├── workflows/
│   └── Intelligent Document Processing (Vision & Routing Fixed).json
├── README.md
└── assets/

Roadmap

Add OCR fallback for low-quality scans

Add Slack / Teams integration

Add database persistence (Postgres / MySQL)

Add fine-tuned document taxonomy model
