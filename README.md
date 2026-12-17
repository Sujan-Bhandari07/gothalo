<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E1B4B,100:06B6D4&height=260&section=header&text=Gothalo%20AI&fontSize=76&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=Many%20agents.%20One%20conversation.&descSize=22&descAlignY=58" alt="Gothalo AI"/>

<a href="#-about">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=760&height=48&lines=Many+agents.+One+conversation.;LangGraph+Orchestration+%7C+Express+Microservices+%7C+RAG;Chat+%C2%B7+Web+Search+%C2%B7+Image+Gen+%C2%B7+PDF+%26+PPT+%C2%B7+RAG" alt="Typing animation"/>
</a>

<br/>

<img src="assets/logo.svg" alt="Gothalo AI logo" width="360" />

<br/>

![Status](https://img.shields.io/badge/status-ready%20to%20deploy-10B981?style=for-the-badge&logo=checkmarx&logoColor=white)
![Architecture](https://img.shields.io/badge/architecture-multi--agent-8B5CF6?style=for-the-badge&logo=langchain&logoColor=white)
![Workspaces](https://img.shields.io/badge/monorepo-npm%20workspaces-CB3837?style=for-the-badge&logo=npm&logoColor=white)

<br/>

![npm workspaces](https://img.shields.io/badge/npm_workspaces-CB3837?style=flat-square&logo=npm&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)

<br/>

[About](#-about) · [Features](#-features) · [Tech Stack](#-tech-stack) · [Architecture](#-architecture) · [Project Structure](#-project-structure) · [Getting Started](#-getting-started) · [Deployment](#-deployment) · [Roadmap](#-roadmap)

<br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:06B6D4,50:8B5CF6,100:0F172A&height=3" alt="divider"/>

</div>

> [!TIP]
> 🚀 **Ready to Deploy.** Gothalo AI is feature-complete for its initial release. See [Deployment](#-deployment) to get it running.

## 📖 About

Gothalo AI is a multi-agent AI platform. Instead of a single chatbot, a coordinating agent routes each request to a specialized agent for chatting, searching the internet, generating images, producing documents, or answering from your own files with retrieval-augmented generation (RAG).

The backend is a set of Express services that communicate asynchronously through RabbitMQ. Agent workflows are built with LangChain and LangGraph on top of LLMs, all in a single npm workspaces repository.

## ✨ Features

| Feature | Description |
| --- | --- |
| 💬 **AI chat** | Conversational chat with an LLM |
| 🌐 **Internet search** | Agent that searches the web to ground answers in current information |
| 🎨 **Image generation** | Generate images from text prompts |
| 📄 **PDF generation** | Create PDF documents from prompts |
| 📊 **PPT generation** | Create slide presentations from prompts |
| 📚 **RAG** | Answer questions from your own uploaded documents |
| 🤝 **Multi-agent orchestration** | A LangGraph workflow that routes tasks to specialized agents |

## 🧰 Tech Stack

| Layer | Technologies |
| --- | --- |
| **Monorepo** | npm workspaces |
| **Frontend** | React, Tailwind CSS |
| **Backend** | Express, TypeScript |
| **Data** | MongoDB with Mongoose, Redis (sessions and caching) |
| **Messaging** | RabbitMQ |
| **AI** | LLMs, LangChain, LangGraph |
| **Media** | Cloudinary |
| **Infrastructure** | Docker, Docker Compose |

## 🏗️ Architecture

```mermaid
flowchart LR
    Client["React Frontend"]
    Gateway["Express API Gateway"]

    subgraph Services["Express Microservices"]
        Auth["Auth Service"]
        Chat["Chat Service"]
        Agent["Agent Service"]
        Docs["Document Service"]
    end

    subgraph AIStack["AI Layer"]
        LC["LangChain"]
        LG["LangGraph Orchestrator"]
        LLM["LLMs"]
    end

    subgraph Agents["Specialized Agents"]
        ChatA["Chat Agent"]
        SearchA["Web Search Agent"]
        ImageA["Image Agent"]
        DocA["PDF / PPT Agent"]
        RagA["RAG Agent"]
    end

    Mongo[("MongoDB")]
    Redis[("Redis")]
    MQ{{"RabbitMQ"}}
    Cloud["Cloudinary"]

    Client -->|"HTTP"| Gateway
    Gateway --> Redis
    Gateway --> MQ
    MQ <--> Auth
    MQ <--> Chat
    MQ <--> Agent
    MQ <--> Docs

    Auth --> Mongo
    Chat --> Mongo
    Docs --> Mongo
    Docs --> Cloud

    Agent --> LG
    LG --> LC
    LC --> LLM
    LG --> ChatA
    LG --> SearchA
    LG --> ImageA
    LG --> DocA
    LG --> RagA
    ImageA --> Cloud
    RagA --> Mongo
```

<!-- VERIFY: service names, agent names, and which components use Mongo/Redis/Cloudinary are inferred from the feature list. Add the vector store and search/image providers you actually use. -->

## 📁 Project Structure

```text
gothalo-ai/
├── apps/          # React frontend (and backend services, if kept here)
├── packages/      # Express services and shared packages
├── assets/        # Logo and static README assets
└── package.json   # npm workspaces root
```

<!-- VERIFY: replace with the actual workspace layout from the "workspaces" field in the root package.json. -->

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Docker and Docker Compose

### Installation

```bash
git clone <your-repository-url>
cd gothalo-ai
npm install
```

### Configuration

<!-- VERIFY: document the real environment files and variables (e.g. from .env.example). None are listed here to avoid inaccuracies. -->

Create the required environment files for MongoDB, Redis, RabbitMQ, Cloudinary, your LLM provider, and any search or image-generation providers, as described in the repository's example env files. Never commit secrets.

### Run locally

```bash
# Start infrastructure (verify the Compose file path and service names)
docker compose up -d

# Run a script in a specific workspace (replace the placeholders)
npm run <script> --workspace=<workspace-name>
```

<!-- VERIFY: replace with the exact scripts defined in each workspace's package.json. -->

## 🚢 Deployment

1. Provision MongoDB, Redis, and RabbitMQ (managed services or containers).
2. Set production environment variables for every service, including Cloudinary and your LLM, search, and image-generation provider keys.
3. Build and start the stack:

```bash
npm run build
docker compose up -d --build
```

<!-- VERIFY: confirm the root build script, the production Compose file name (e.g. -f docker-compose.prod.yml), and the host/platform you deploy to. -->

## 🗺️ Roadmap

![Progress](https://img.shields.io/badge/progress-6%20of%208%20milestones-10B981?style=for-the-badge)

- [x] 💬 AI chat
- [x] 🤝 LangGraph multi-agent orchestration
- [x] 🌐 Internet search agent
- [x] 📚 RAG over uploaded documents
- [x] 🎨 Image generation
- [x] 📄 PDF and 📊 PPT generation
- [ ] 🧪 Expanded testing and CI/CD
- [ ] 📈 Monitoring and observability

<!-- VERIFY: adjust checkmarks and planned items to match reality. -->

## 📄 License

A license has not yet been specified for this project.

<!-- VERIFY: if a LICENSE file exists in the repository, replace this section with its name and a link. -->

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=15&duration=3800&pause=1400&color=38BDF8&center=true&vCenter=true&width=520&height=34&lines=Gothalo+AI+%C2%B7+Many+agents.+One+conversation.;Orchestrated+with+LangGraph+%7C+Built+by+Sujan+Bhandari" alt="Footer"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E1B4B,100:06B6D4&height=120&section=footer" alt="Footer wave"/>

</div>
