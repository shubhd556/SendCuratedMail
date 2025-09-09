# SendCuratedMail

A lightweight, configurable project to send curated, personalized emails at scale — suitable for cold outreach, newsletters, or any mass-personalized emailing flows.

> This README walks through **Google Cloud Console** setup first (OAuth, APIs, deployment) and then explains how to use the project to send automated curated mails safely and effectively.

---

## Table of contents

1. [What is this project?](#what-is-this-project)
2. [Core features](#core-features)
3. [Prerequisites](#prerequisites)
4. [Google Cloud Console setup (step-by-step)](#google-cloud-console-setup-step-by-step)
5. [Authentication & transport options](#authentication--transport-options)
6. [Deployment options (Cloud Functions / Cloud Run)](#deployment-options-cloud-functions--cloud-run)
7. [Scheduling with Cloud Scheduler](#scheduling-with-cloud-scheduler)
8. [How to use this project (workflows & examples)](#how-to-use-this-project-workflows--examples)
9. [CSV / data input format & templating](#csv--data-input-format--templating)
10. [Deliverability & compliance tips (cold emailing)](#deliverability--compliance-tips-cold-emailing)
11. [Environment variables / config](#environment-variables--config)
12. [Testing & local development](#testing--local-development)
13. [Troubleshooting](#troubleshooting)
14. [Contributing](#contributing)
15. [License](#license)

---

## What is this project?

**SendCuratedMail** is a small, flexible system to send personalized emails to a list of recipients. It focuses on:

* Curating and personalizing message bodies using simple templates.
* Sending programmatically through one of several transports (Gmail API / SMTP / Email provider API).
* Deploying to Google Cloud so sending can be automated and scheduled.

Use cases: cold outreach to companies, curated updates to a segmented list, batch transactional messages, or lightweight drip campaigns.

---

## Core features

* Personalization tokens in templates (e.g. `{{first_name}}`, `{{company}}`).
* CSV-driven recipient lists and per-recipient variables.
* Safe sending with rate-limiting and batching options.
* Pluggable transport: Gmail API, SMTP, or third-party providers (SendGrid/SES).
* Simple logging and retry semantics to handle transient failures.

---

## Prerequisites

* Google Cloud account.
* A project created in Google Cloud Console.
* Python 3.9+ (if running locally) or a container runtime for Cloud Run.
* (Optional) SendGrid / Mailgun API key if you prefer provider APIs over Gmail/SMTP.

---

## Google Cloud Console setup (step-by-step)

These steps prepare a project to run scheduled, automated sends from Google Cloud (Cloud Functions or Cloud Run) using a secured credential method.

> Notes: If you plan to use Gmail API to send as a regular Gmail account, you will generally need to complete an OAuth flow and store user credentials. For domain-wide delegation (service account acting on many users) you need a Workspace (G Suite) admin and additional steps. Using a transactional email provider (SendGrid/Mailgun/SES) is usually simpler for mass outreach.

### 1. Create / select a Google Cloud Project

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project or select an existing one.
3. Note the **Project ID** — you will use it when deploying.

### 2. Enable required APIs

Enable the following APIs from the **APIs & Services > Library** page:

* **Cloud Functions API** or **Cloud Run API** (depending on your target deployment).
* **Cloud Scheduler API** (for cron-style scheduling).
* **Secret Manager API** (recommended for storing API keys / credentials).
* **Gmail API** (only if you plan to use Gmail as the sending transport).

### 3. Configure OAuth consent screen (if using Gmail API)

If you use the Gmail API with OAuth2 you must configure an OAuth consent screen:

1. Go to **APIs & Services > OAuth consent screen**.
2. Choose **External** (typical) or **Internal** (only for Workspace org users).
3. Fill required fields (app name, support email, developer contact).
4. Add the needed scopes — e.g. `https://www.googleapis.com/auth/gmail.send`.
5. Save and (if requested) publish the app. For production/large user bases, Google may require verification for sensitive scopes.

### 4. Create OAuth credentials (if using Gmail API)

1. In **APIs & Services > Credentials**, click **Create Credentials > OAuth client ID**.
2. Choose **Web application** or **Desktop app** depending on flow.
3. For web apps, add authorized redirect URIs (e.g. `http://localhost:8080/oauth2callback` for local testing).
4. Download the `credentials.json` file — this will be used for the OAuth flow to obtain refresh tokens.

> Important: For server-to-server sending without user interaction, OAuth via service account is not supported for consumer Gmail accounts — service accounts only work for Google Workspace domain-wide delegation.

### 5. (Recommended) Create a Service Account for deployments

1. Go to **IAM & Admin > Service Accounts** and create a service account — e.g. `send-curated-mail-runner`.
2. Grant only the minimum roles needed (e.g. Cloud Run Invoker, Secret Manager Secret Accessor if reading secrets).
3. Create and download a JSON key only if you need local testing with that service account. Avoid storing keys in repos — prefer Secret Manager.

### 6. Store secrets safely (use Secret Manager)

* Store API keys, OAuth refresh tokens, SMTP passwords, and other secrets in **Secret Manager**.
* Grant your Cloud Run / Cloud Function runtime service account access to the specific secrets.

### 7. Set up Cloud Scheduler (optional)

* Create a Cloud Scheduler job to trigger your Cloud Function or Cloud Run endpoint on a cron schedule.
* When creating the job, you can supply a JSON payload (e.g. which template to run) and select Auth to sign the request using the service account.

---

## Authentication & transport options

Choose the transport that fits your use case and scale:

### A. Gmail API (OAuth2)

* Good for low-volume sends from a single Gmail account or G Suite account.
* Requires OAuth consent & refresh token; watch out for sending limits and Google policies.
* Not recommended for cold outreach at scale.

### B. SMTP (Gmail SMTP or other SMTP relay)

* Easy to set up if you have SMTP credentials.
* May be throttled or blocked for mass cold emailing.

### C. Provider API (SendGrid / Mailgun / SES)

* Best option for higher throughput and better deliverability features.
* Use provider API keys stored in Secret Manager.

---

## Deployment options (Cloud Functions / Cloud Run)

Two common deployment strategies:

### Cloud Functions

* Simpler for small single-purpose scripts.
* Configure an HTTP-triggered function and call it via Cloud Scheduler.
* Ideal for lightweight jobs that finish quickly.

### Cloud Run

* Container-based; good for longer running jobs and more complex dependencies.
* Use a small container image that pulls code from the repo and runs the sending worker.
* Cloud Run plus Cloud Scheduler gives robust scheduling and more control.

Deployment example (Cloud Run using gcloud):

```bash
# Build and deploy to Cloud Run
gcloud builds submit --tag gcr.io/PROJECT_ID/send-curated-mail
gcloud run deploy send-curated-mail --image gcr.io/PROJECT_ID/send-curated-mail --platform managed --region us-central1 --allow-unauthenticated
```

(Replace `PROJECT_ID` and `region` appropriately. Prefer `--no-allow-unauthenticated` and secure invocation with Cloud Scheduler + service account.)

---

## Scheduling with Cloud Scheduler

1. Create a Cloud Scheduler job that sends an authenticated HTTP POST to your Cloud Run service or Cloud Function URL.
2. Supply a payload like `{"template": "monthly_outreach","csv_secret": "recipients-v1"}` to tell the job which dataset and template to run.
3. Use the `service account` for authentication so only authorized jobs can call the endpoint.

---

## How to use this project (workflows & examples)

Typical workflows:

### A. One-off batch send (local)

1. Prepare `recipients.csv` with personalization columns.
2. Provide credentials in a `.env` or use local secret files (for testing only).
3. Run the local script (example):

```bash
python send_batch.py --template templates/welcome.md --recipients data/recipients.csv --dry-run
```

`--dry-run` should print rendered messages and recipients without sending.

### B. Scheduled automated run (Cloud)

1. Deploy to Cloud Run or Cloud Functions.
2. Add secrets to Secret Manager (API keys, OAuth refresh tokens).
3. Create Cloud Scheduler job to trigger the endpoint daily/weekly.
4. Monitor logs in Cloud Logging.

---

## CSV / data input format & templating

**Example CSV (recipients.csv)**

```csv
email,first_name,last_name,company,role,signup_date
alice@example.com,Alice,Sharma,Acme Corp,Head of Data,2024-11-12
bob@example.com,Bob,Verma,Zenith Labs,CTO,2025-02-01
```

**Template example (templates/outreach.md)**

```
Subject: Quick intro — {{company}} & a possible win

Hi {{first_name}},

I noticed {{company}} recently ...

Regards,
Parth
```

The project uses a simple templating engine to replace `{{var}}` with CSV columns.

---

## Deliverability & compliance tips (cold emailing)

* **Warm-up & throttle**: Start slow and increase volume gradually to avoid spam flags.
* **Respect unsubscribe**: Always include an unsubscribe link or instruction and honor requests.
* **Personalize**: Generic bulk emails get lower engagement and more spam complaints.
* **Use a reputable sending provider**: Provider APIs (SendGrid, SES) are better for reputation and deliverability.
* **Mailing limits**: Gmail and other providers have daily send limits — check provider docs.
* **Track bounces & complaints**: Remove invalid addresses and suppress on complaint.
* **Legal**: Comply with local anti-spam laws (CAN-SPAM, GDPR, etc.).

---

## Environment variables / config

Store secrets in Secret Manager and map them into the runtime. Common variables:

* `TRANSPORT` — `gmail` | `smtp` | `sendgrid`
* `SENDGRID_API_KEY`
* `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`
* `GMAIL_CREDENTIALS_SECRET` — Secret Manager name containing OAuth credentials/refresh token
* `BATCH_SIZE` — how many emails to attempt per run
* `RATE_LIMIT_PER_MINUTE` — throttle setting
* `FROM_EMAIL`, `FROM_NAME`

Example `.env` (for local development only):

```
TRANSPORT=smtp
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=bot@example.com
SMTP_PASS=supersecret
FROM_EMAIL=bot@example.com
BATCH_SIZE=20
RATE_LIMIT_PER_MINUTE=30
```

---

## Testing & local development

* Use `--dry-run` to validate templating and output.
* Use a test mailbox (not your production mailbox) to observe how messages appear to recipients.
* Consider Mailtrap / Mailhog for local email testing.
* Run unit tests for templating and rate-limiting logic.

---

## Troubleshooting

* **OAuth errors**: Ensure your OAuth client is configured and you have a valid refresh token. Check scopes and consent screen status.
* **Permission denied when Cloud Scheduler calls Cloud Run**: Ensure the Scheduler job uses a service account with Cloud Run Invoker role.
* **High bounce / spam**: Slow down sending, check content, and use a verified sending domain.

---

## Contributing

Contributions welcome. Suggested areas:

* Add provider adapters (SES, Mailgun)
* Add richer templating (conditional blocks, loops)
* Add automatic unsubscribe handling and suppression lists
* Add monitoring dashboards (Stackdriver / Grafana)

Please open issues or PRs against the repository.

---

## License

Specify your project license here (e.g. MIT). Add a `LICENSE` file in the repo.

---

## Final notes

This README provides a practical, secure path to run curated, personalized email workflows on Google Cloud. If you'd like, I can tailor the README to the exact code in the repository (add commands, exact filenames, and example outputs) — just tell me whether you prefer **Gmail API**, **SMTP**, or a **provider API** (SendGrid/Mailgun/SES) and I will update the README to match the repository code and config names.
