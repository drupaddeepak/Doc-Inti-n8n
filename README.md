Based on the n8n workflow file you provided, here is a comprehensive README.md file tailored for a GitHub repository.
I have designed this to be professional and ready to copy-paste. It includes setup instructions, a breakdown of the logic, and a security warning regarding the hardcoded API key found in your configuration node.
________________________________________
Intelligent Document Processing with n8n & Gemini AI
This repository contains an advanced Intelligent Document Processing (IDP) workflow built for n8n.
The pipeline automatically ingests documents from Google Drive, utilizes Google Gemini to analyze and classify content (Invoices, Contracts, etc.), and routes the data to appropriate platforms (Google Sheets, Notion, Telegram) before emailing a summary to stakeholders.
🚀 Features
•	📂 Automated Ingestion: Watches a specific Google Drive folder for new file uploads.
•	🧠 AI Analysis: Uses Google Gemini (Flash) to extract structured data, including:
o	Document Type (Invoice, Contract, Report, etc.)
o	Priority Level (High, Medium, Low)
o	Key Entities (Dates, Amounts, Parties involved)
o	Sentiment & Risk Analysis
•	twisted_rightwards_arrows: Smart Routing:
o	Financial Docs: Logs details directly into Google Sheets.
o	Contracts: Creates new pages in a Notion database.
o	High Priority: Sends instant alerts via Telegram.
•	📢 Automated Reporting: Generates a human-readable executive summary using AI and emails it to stakeholders.
🛠️ Workflow Overview
The workflow consists of four main stages:
1.	Ingestion: Monitors Google Drive -> Downloads File -> Extracts Text.
2.	Intelligence: Sends text to Gemini AI -> Parses JSON output -> Validates data.
3.	Routing & Action: Switches path based on documentType and priority.
4.	Notification: Merges paths -> Generates Summary -> Emails Stakeholder.
📋 Prerequisites
To run this workflow, you need the following accounts and n8n credentials:
•	Google Cloud Console: Drive API and Gemini (PaLM) API enabled.
•	Google Sheets: A sheet with columns for Document Type, Vendor, Amount, etc.
•	Notion: An integration token and a database shared with that integration.
•	Telegram: A bot token and your Chat ID.
•	SMTP Server: For sending the final email summary.
⚙️ Configuration
1. Environment Variables (Nodes)
After importing the workflow, you must update the Workflow Configuration1 node and specific service nodes with your IDs:
Node Name	Setting to Update	Description
Watch Uploads Folder	Folder ID	The Google Drive folder ID to monitor.
Workflow Config	stakeholderEmail	The email address to receive summaries.
Save Financial Data	Document ID	Your Google Sheet ID.
Save Contract to Notion	Database ID	Your Notion Database ID.
Send High Priority Alert	Chat ID	Your Telegram Chat ID.
Export to Sheets
2. Credentials
Ensure the following credentials are set up in your n8n instance:
•	Google Drive OAuth2 API
•	Google Gemini(PaLM) Api
•	Google Sheets OAuth2 API
•	Notion API
•	Telegram API
•	SMTP Account
📥 Installation
1.	Clone this repository (or download the JSON file).
2.	Open your n8n dashboard.
3.	Click "Import from File" and select Intelligent Document Processing (Vision & Routing Fixed).json.
4.	Open the workflow and double-check all credential connections (they may need to be re-selected).
5.	Activate the workflow.
📄

