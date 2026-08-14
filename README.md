<p align="center">
  <img src="assets/banner/gmail_ai_labeler_banner.png" alt="AI Gmail Labeler" width="100%">
</p>

# AI Gmail Labeler 📬🤖

A local AI-powered Gmail automation that reads incoming emails, classifies them, and automatically applies the appropriate Gmail labels.

## 🎯 Design Challenge

> **Help people with busy inboxes automatically organize incoming emails without manually reviewing and categorizing every message.**

The project uses a local LLM to understand an email's **sender, subject, and body**, determine what the email represents, and let an n8n workflow apply the corresponding Gmail label.

My implementation focuses on **job-application emails**, using categories such as:

`INTERVIEW` · `OFFER` · `ASSESSMENT` · `APPLICATION_RECEIVED` · `APPLICATION_UPDATE` · `REJECTION`

However, the architecture is intentionally generic. The same workflow can classify emails for customer support, university applications, sales leads, newsletters, invoices, project communication, or virtually any custom labeling system.

---

## 🏗️ Architecture

<p align="center">
  <img src="assets/architecture/architecture.png" alt="AI Gmail Labeler Architecture" width="100%">
</p>

The system combines:

- ⚙️ **n8n** — workflow orchestration
- 🐳 **Docker** — containerized n8n environment
- 🦙 **Ollama** — local LLM runtime
- 🧠 **Qwen3:8B** — email classification
- 📧 **Gmail API** — reading emails and applying labels
- ☁️ **Google Cloud** — OAuth configuration and Gmail API access

Besides the practical email-classification use case, the project is also an interesting **DevOps and automation exercise**: containerization, API authentication, local AI inference, structured LLM output, workflow orchestration, and external-service integration all come together in one relatively small system.

---

## 🚀 Getting Started

Everything required to reproduce the project is documented in:

### → [`SETUP.md`](SETUP.md)

It walks through the setup of Docker, n8n, Ollama, Qwen, Google Cloud, Gmail API access, and the workflow itself.

The Docker configuration used by the project is available in:

### → [`compose.yaml`](compose.yaml)

---

## 📁 Repository Structure

```text
gmail-ai-labeler/
│
├── assets/
│   ├── architecture/
│   │   └── architecture.png
│   │
│   ├── banner/
│   │   └── gmail_ai_labeler_banner.png
│   │
│   ├── docker/
│   │   └── docker_compose_success.png
│   │
│   ├── google/
│   │   └── google_cloud.png
│   │
│   ├── n8n/
│   │   ├── n8n_account.png
│   │   └── n8n_workflow.png
│   │
│   └── other/
│       └── guy_peeking.png
│
├── compose.yaml
├── SETUP.md
└── README.md
```

---

## 💡 Make It Your Own

The job-application classifier is just one implementation.

Change the **LLM prompt, categories, Gmail labels, or workflow logic**, and the same architecture can be adapted for:

- customer support
- university applications
- invoices
- sales leads
- newsletters
- project communication
- or your own inbox chaos

The interesting part is not only the use case — it is connecting **Docker, n8n, Gmail, Google Cloud, Ollama and a local LLM** into one automated system.

---

## 🤝 Need a Hand?

<p align="center">
  <img src="assets/other/guy_peeking.png" alt="Need some help?" width="420">
</p>

If something gets confusing, breaks during setup, or you want to build your own version of the system, feel free to reach out.

<p align="center">
    <b>
        Dimitar Barev
    </b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dimitarbarev/">LinkedIn</a>
  &nbsp; • &nbsp;
  <a href="https://portfolio-theta-dun-ejq1lqeyg0.vercel.app/">Portfolio</a>
</p>

<p align="center">
  <b>Build it. Break it. Adapt it. Make it yours. 🚀</b>
</p>
