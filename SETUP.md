# Setup Guide

<div align="center">

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/google/google-original.svg" width="55" height="55" alt="Gmail" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/n8n" width="55" height="55" alt="n8n" />
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="55" height="55" alt="Docker" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/ollama/white" width="55" height="55" alt="Ollama" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/qwen/white" width="55" height="55" alt="Qwen" />
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/googlecloud/googlecloud-original.svg" width="55" height="55" alt="Google Cloud" />
</p>

### Gmail · n8n · Docker · Ollama · Qwen · Google Cloud

**Local AI-powered email classification and automatic Gmail labeling**

</div>

This guide explains how to set up the AI Gmail Labeler locally using **Gmail**, **n8n**, **Docker**, **Ollama**, and **Qwen**.

---

## 1. Install Docker 🐳

Install Docker Desktop and make sure it is running.

---

## 2. Run n8n ⚙️ 🐳

n8n will run locally inside a **Docker container**.

The repository already includes a [`compose.yaml`](./compose.yaml) file containing the required Docker configuration, including the n8n image, port, timezone, and persistent storage.

Make sure **Docker Desktop is running**, open a terminal in the project's root directory, and execute:

```bash
docker compose up -d
```

Docker will automatically read `compose.yaml`, download the n8n image if necessary, and start the n8n container in the background.

<img src="./assets/docker/docker_compose_success_execution.png" alt="n8n Workflow" width="800">

Once the container is running, open:

```text
http://localhost:5678
```

Your n8n instance should now be available.

You can verify that the container is running with:

```bash
docker ps
```

To stop the n8n instance later, run:

```bash
docker compose down
```

> **Note:** The Docker volume defined in `compose.yaml` provides persistent storage, so your n8n data is preserved when the container is stopped or restarted.


Create your n8n account and a new workflow.

<img src="./assets/n8n/n8n_account.png" alt="n8n Workflow" width="800">

---

## 3. Install Ollama 🦙

Install Ollama(https://ollama.com/download) on your machine.

Pull the model:

```bash
ollama pull qwen3:8b
```

Test that Ollama is available:

```bash
curl http://localhost:11434/api/tags
```

---

## 4. Connect Ollama to n8n 🦙 ⚙️

Create Ollama credentials in n8n.

Use:

```text
http://host.docker.internal:11434
```

Select:

```text
qwen3:8b
```

as the model.

---

## 5. Enable the Gmail API 📧

In Google Cloud:

1. Create a new project.
2. Enable the **Gmail API**.
3. Configure the OAuth consent screen.
4. Add your Gmail account as a test user.
5. Create an OAuth client of type **Web application**.

Use the redirect URL shown by n8n as the authorized redirect URI.

<img src="./assets/google/google_cloud.png" alt="n8n Workflow" width="800">

---

## 6. Connect Gmail to n8n 📧 ⚙️

Create Gmail credentials in n8n and sign in with Google.

Grant the permissions required to:

* Read emails
* Apply and manage labels

---

## 7. Create Gmail Labels 🏷️ 📧

Example labels:

```text
AI/
├── INTERVIEW
├── OFFER
├── ASSESSMENT
├── APPLICATION_RECEIVED
├── APPLICATION_UPDATE
├── REJECTION
└── PROCESSED
```

`AI/PROCESSED` can be hidden from the Gmail sidebar.

In the project `AI/` is used as a parent folder and the rest are sub-folders from it.

---

## 8. Fetch Relevant Emails 📥

Use a Gmail **Get Many Messages** node.

You can choose how many email you want to fetch at a time.

Example configuration:

```text
Search:
category:primary newer_than:7d
```

Also enable:

```text
Unread emails only
```

Later, exclude already processed emails:

```text
category:primary newer_than:7d -label:"AI/PROCESSED"
```

---

## 9. Prepare the Email 📝

Use an **Edit Fields** node and keep only:

```text
message_id
sender
subject
body
```

Example mappings:

```text
message_id = {{$json.id}}
sender     = {{$json.headers.from}}
subject    = {{$json.headers.subject}}
body       = {{$json.text.slice(0,1500)}}
```

---

## 10. Classify with Qwen 🧠

Use a **Basic LLM Chain** connected to:

* 🦙 Ollama Chat Model
* 🧩 Structured Output Parser

Example user prompt:

```text
You are an email classifier for job-application emails.

Classify the email into exactly one category:

INTERVIEW
OFFER
ASSESSMENT
APPLICATION_RECEIVED
APPLICATION_UPDATE
REJECTION
OTHER

Rules:
- If the email is unrelated to a job application, set job_related=false and category=OTHER.
- APPLICATION_RECEIVED = confirmation that an application was submitted/received.
- APPLICATION_UPDATE = status update that is not an interview, offer, assessment, or rejection.
- Do not infer information that is not present.
- Return only data matching the required output schema.

Sender:
{{ $json.sender }}

Subject:
{{ $json.subject }}

Body:
{{ $json.body }}
```

Expected output:

```json
{
  "job_related": true,
  "category": "INTERVIEW",
  "confidence": 0.98
}
```

---

## 11. Route the Result 🔀

Add an **IF** node:

```text
job_related == true
```

If false, skip visible labels and only mark the email as processed.

If true, use a **Switch** node based on:

```text
{{$json.output.category}}
```

Create one route for each classification category.

---

## 12. Apply Gmail Labels 📧 🏷️

For every Switch route, add a Gmail node that applies the matching label.

Use the original message ID:

```text
{{ $('Edit Fields').item.json.message_id }}
```

After the visible label is applied, add:

```text
AI/PROCESSED
```

---

## 13. Schedule the Workflow ⏱️ ⚙️

Add a **Schedule Trigger** and run the workflow every few minutes.

Example:

```text
Every 5 minutes
```

Activate the workflow once testing is complete.

---

## Final Flow 🚀

<img src="./assets/n8n/n8n_workflow.png" alt="n8n Workflow" width="800">


Explained: 

```text
Schedule Trigger
        ↓
Get Unread Primary Emails
        ↓
Prepare Email
        ↓
Qwen Classification
        ↓
Job Related?
   ├── No → AI/PROCESSED
   └── Yes
          ↓
        Switch
          ↓
      Apply Label
          ↓
      AI/PROCESSED
```

The same workflow can be adapted for **any Gmail classification use case** by changing the AI prompt and Gmail labels.
