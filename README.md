# Loan Support Email Classifier

A Python project that sorts customer emails for a loan support team. It labels each email by **intent**, **loan type**, **sub-process** and **message type**, stores the results in SQLite, and can auto-reply to new Gmail messages.

There are two classification approaches in this repo:

1. **LLM-based classifier**: uses Azure OpenAI (GPT-4.1) to classify emails in bulk from a CSV, or one at a time through a desktop GUI.
2. **Keyword-based Gmail auto-responder**: reads unread Gmail messages, classifies them with a keyword lookup table, flags repeat emails from the same sender, and sends an acknowledgement reply.

---

## Features

- Classifies emails into 15 intents, 30+ loan types, 19 sub-processes and 6 message types
- Handles multilingual emails (English, Hindi/Hinglish, Spanish, French) through the LLM
- Detects email language with `langdetect`
- Tkinter GUI to classify a single email and view past classifications
- Gmail integration that reads unread emails, classifies them, replies and marks them as read
- Duplicate detection: flags an email if the same sender sent a related request in the last 24 hours, and sends a different reply
- All results are logged to a local SQLite database

---

## Project Structure

| File | What it does |
|---|---|
| `email_classifier.py` | Batch-classifies `email_dataset.csv` with Azure OpenAI and writes `email_classified_output.csv` |
| `email_gui.py` | Tkinter app to classify one email (email ID, subject, body) and view saved logs |
| `extension.py` | Gmail auto-responder using keyword classification and duplicate checking |
| `prompt.sql` | Creates and fills the `keyword_mapping` table used by `extension.py` |
| `run_sql.py` | Runs `prompt.sql` against `email_classification.db` |
| `view_mapping.py` | Prints every row in the `keyword_mapping` table |
| `trail.py` | Inserts a test row into the `emails` table |
| `email_dataset.csv` | Sample input: 15 customer emails in 4 languages |
| `email_classified_output.csv` | Sample output from `email_classifier.py` |

---

## Classification Categories

**Intent:** New Loan Inquiry, Loan Closure, Repayment Issue, Interest Rate Query, Document Submission, Loan Status Update, Prepayment Request, Part-Payment Request, Balance Transfer Request, Top-Up Loan Request, Loan Statement Request, Loan Eligibility Check, Co-Applicant or Guarantor Issue, Loan Rejection Appeal, General Query

**Loan type:** Home, Vehicle/Auto, Personal, Education, Gold, Business, MSME, Agriculture, Credit Card and more (falls back to *General Loan*)

**Sub-process:** Account Opening, Account Closure, Disbursement, Foreclosure, Collection Process, Payment Handling, Refund Request, Charges & Fees, Loan Restructuring, Feedback or Complaint, Legal Related, Settlement, Document Submission, Recovery, Loan Status Check, Co-applicant or Guarantor Issues, Eligibility Check, Statement Request, General Sub-process

**Message type:** Query, Request, Complaint, Feedback, Technical Issue, General Communication

---

## Setup

### 1. Install dependencies

```bash
pip install pandas langdetect openai google-api-python-client google-auth google-auth-oauthlib
```

`tkinter` and `sqlite3` come with Python.

### 2. Azure OpenAI credentials

Set your Azure OpenAI key and endpoint as environment variables instead of writing them in the code:

```bash
# macOS / Linux
export AZURE_OPENAI_API_KEY="your-key"
export AZURE_OPENAI_ENDPOINT="https://your-resource.cognitiveservices.azure.com/"

# Windows (PowerShell)
$env:AZURE_OPENAI_API_KEY="your-key"
$env:AZURE_OPENAI_ENDPOINT="https://your-resource.cognitiveservices.azure.com/"
```

### 3. Gmail API (only for `extension.py`)

1. Create a project in Google Cloud Console and enable the **Gmail API**.
2. Create OAuth credentials (Desktop app) and download the file as `credentials.json` into the project folder.
3. On first run, a browser window opens to sign in. A `token.json` file is saved for later runs.

---

## Usage

### Batch classify a CSV

```bash
python email_classifier.py
```

Reads `email_dataset.csv` (needs a `Content` column) and saves `email_classified_output.csv` with `language`, `intent`, `loan_type`, `sub_process` and `message_type` columns.

### Classify a single email in the GUI

```bash
python email_gui.py
```

Enter the email ID, subject and body, then click **Classify Email**. Results are saved to `email_classification.db`. Click **View All Logs** to see past entries.

### Run the Gmail auto-responder

```bash
python run_sql.py      # one-time: load keyword mappings
python extension.py    # process unread emails
```

For each unread inbox email, the script:
1. Classifies it using the keyword table
2. Checks whether the sender sent a related request in the past 24 hours
3. Saves the result to the database with a duplicate tag
4. Replies with either a standard acknowledgement or a "we've already received your request" message
5. Marks the email as read

Use `python view_mapping.py` to inspect the keyword table.

---

## Sample Output

| Content | Language | Intent | Loan Type | Sub-process | Message Type |
|---|---|---|---|---|---|
| I would like to close my car loan. Kindly share the steps. | en | Loan Closure | Vehicle Loan / Auto Loan | Foreclosure | Request |
| Bonjour, je souhaite savoir comment fermer mon compte de prêt immobilier. | fr | Loan Closure | Home Loan | Account Closure | Query |
| I missed my EMI payment this month. Can you help? | en | Repayment Issue | General Loan | Collection Process | Request |

