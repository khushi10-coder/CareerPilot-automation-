# 🚀 CareerPilot AI – AI-Powered Career Assistant

An intelligent career management and resume automation system that uses **n8n, GitHub API and OpenAI** to analyze GitHub repositories, extract technical skills, build professional career profiles and generate resumes.

## 🎯 Project Objective

To automate repetitive career management tasks by transforming GitHub project information into structured professional profiles and updated resumes.

## ⚙️ Key Features

- 🔗 Fetches repositories directly from GitHub.
- 🔍 Detects new and updated repositories.
- 📄 Extracts project information from README files.
- 🤖 Uses OpenAI to analyze projects and identify technical skills.
- 📊 Generates structured career profiles.
- 📝 Automates resume content creation.
- 📑 Supports PDF and editable DOCX resume generation.
- ⏰ Supports scheduled workflow execution.

## 🏗️ Workflow Architecture

```mermaid
flowchart TD
    A["GitHub API"] --> B["Repository Tracking"]
    B --> C["Change Detection"]
    C --> D["README Extraction"]
    D --> E["AI Project Analysis"]
    E --> F["Project Data Storage"]
    F --> G["Career Profile Builder"]
    G --> H["Resume Formatter"]
    H --> I["PDF Resume"]
    H --> J["DOCX Resume"]
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| GitHub API | Repository integration |
| OpenAI | AI-powered project analysis |
| JavaScript | Data processing |
| HTML | Resume formatting |
| PDF.co | PDF generation |
| DOCX | Editable resume generation |

## 📂 Project Structure

```text
CareerPilot-AI/
│
├── README.md
├── workflow/
│   └── CareerPilot_AI_Workflow.json
├── screenshots/
│   └── workflow-overview.png
└── docs/
    └── architecture.md
```

## ▶️ Getting Started

1. Clone this repository.
2. Open your n8n instance.
3. Import the exported workflow JSON.
4. Configure GitHub, OpenAI and other required credentials.
5. Execute the workflow.
6. Verify project analysis and resume generation.

## 🔮 Future Enhancements

- LinkedIn profile integration.
- AI-powered LinkedIn post generation.
- Job discovery and matching.
- Skill gap analysis.
- Personalized career recommendations.
- Approval-based job application automation.

## 👩‍💻 Developer

**Khushi Nanekar**

B.Tech CSE – AI & ML | Vishwakarma University, Pune

- GitHub: [khushi10-coder](https://github.com/khushi10-coder)
- LinkedIn: [Khushi Nanekar](https://linkedin.com/in/khushi-nanekar-3249532b8)

---

⭐ *CareerPilot AI – Automating career management, one workflow at a time.*
