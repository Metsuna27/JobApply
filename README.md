\# JobApply-Agent



AI-powered job application automation and candidate matching system built with n8n, Google Gemini, Docker and Gotenberg.



\## Overview



JobApply-Agent aims to streamline the job application process by collecting job opportunities, analyzing candidate compatibility and generating personalized application documents.



The project uses a candidate knowledge base derived from real GitHub projects and personal contributions to improve application relevance and reduce AI-generated inaccuracies.



\## Features



\### Candidate Knowledge Base



\- GitHub repository discovery

\- Programming language and technology detection

\- Technical file analysis

\- Personal contribution and commit analysis

\- AI-powered project analysis

\- Candidate skill validation

\- Structured JSON knowledge base generation



\### Job Application Automation



\- Gmail job alert processing

\- LinkedIn and Indeed job offer extraction

\- Duplicate detection

\- Job description extraction

\- AI-powered candidate matching

\- Job opportunity filtering

\- Application tracking using n8n Data Tables

\- Personalized cover letter generation

\- HTML-to-PDF conversion

\- Original CV extraction

\- AI-assisted CV adaptation



\## Technology Stack



| Technology | Purpose |

|---|---|

| n8n | Workflow automation |

| Google Gemini | AI analysis and content generation |

| Docker Compose | Infrastructure orchestration |

| Gotenberg | PDF generation |

| JavaScript | Data processing and business logic |

| GitHub API | Repository and contribution analysis |

| Gmail API | Job alert processing |

| JSON | Structured data storage |



\## Getting Started



\### Prerequisites



\- Docker

\- Docker Compose

\- Google Gemini API credentials

\- Gmail OAuth2 credentials



\### Installation



Clone the repository and create the local directories required by Docker Compose:



```bash

mkdir -p cv applications knowledge sources

docker compose up -d

```



Access n8n at:



http://localhost:5678



Import the JSON workflows from the `workflows/` directory.



Configure the required credentials, Data Tables and local candidate files before running the workflows.



\## Project Structure



```text

JobApply-Agent/

├── compose.yaml

├── workflows/

│   ├── candidate-knowledge-base.json

│   └── jobapply-linkedin-indeed.json

├── cv/

├── knowledge/

├── sources/

├── applications/

├── .gitignore

└── README.md

```



Personal documents and candidate data are excluded from version control.



\## Roadmap



\- \[x] Docker infrastructure

\- \[x] Candidate knowledge base workflow

\- \[x] Job offer extraction workflow

\- \[x] AI-powered job matching

\- \[x] Cover letter generation workflow

\- \[x] PDF conversion workflow

\- \[ ] Complete knowledge base integration

\- \[ ] Complete personalized CV generation

\- \[ ] Human approval workflow

\- \[ ] Automated application submission

\- \[ ] Response tracking and follow-up

\- \[ ] End-to-end testing



\## Security and Privacy



Workflow exports exclude stored credential references, pinned data and static data.



Personal documents, generated applications and candidate knowledge files are not included in the repository.



\## Project Status



Under active development.



The current implementation includes two n8n workflows containing a total of 49 nodes. End-to-end validation is ongoing.

