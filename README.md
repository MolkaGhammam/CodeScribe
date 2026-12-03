
<div align="center">

# 🧠 CodeScribe

### AI-powered technical documentation, directly within your IDE

*Turning complex source code into meaningful, accessible and intelligent documentation.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Artificial Intelligence](https://img.shields.io/badge/Artificial_Intelligence-6D28D9?style=for-the-badge)
![NLP](https://img.shields.io/badge/NLP-2563EB?style=for-the-badge)
![REST API](https://img.shields.io/badge/REST_API-0096D6?style=for-the-badge)

🎓 **Engineering Final-Year Project** · 🏢 **Tritux Group** · 🤖 **Applied Artificial Intelligence**

**February – August 2025**

</div>

---

## 📖 Overview

CodeScribe is an AI-powered developer tool designed to automate the generation of technical documentation from source code.

By combining source code analysis, natural language processing and AI-powered text generation, CodeScribe transforms complex software components into structured, human-readable technical explanations.

Integrated directly into IntelliJ IDEA through a custom Kotlin plugin, the solution brings artificial intelligence into the developer's everyday workflow, reducing the gap between writing code and understanding it.

The project was developed during my six-month final-year engineering internship at Tritux Group.

---

## 🎯 The problem

Technical documentation is essential to software maintainability, knowledge transfer and developer onboarding. However, it is often incomplete, outdated or time-consuming to produce.

As codebases grow, understanding the responsibilities of existing classes, methods and components becomes increasingly challenging.

CodeScribe was designed around a fundamental question:

> What if artificial intelligence could help developers understand and document their code without leaving their development environment?

Rather than treating documentation as a separate manual task, CodeScribe integrates AI-assisted documentation into the software development workflow.

---

## ✨ Features

| | Feature | Purpose |
|---|---|---|
| 🔍 | Source code analysis | Extract meaningful information from classes and functions |
| 🧠 | AI-powered documentation | Transform source code into understandable technical descriptions |
| 🧩 | IntelliJ IDEA integration | Access documentation features directly within the IDE |
| 💬 | Documentation-based Q&A | Ask questions and explore generated technical documentation |
| 🔗 | REST API integration | Enable communication between the IDE plugin and the AI backend |
| ⚡ | Developer workflow automation | Reduce repetitive manual documentation tasks |
| 📚 | Knowledge accessibility | Make existing software components easier to understand |

---

## 🤖 Artificial intelligence at the core

CodeScribe explores the practical application of artificial intelligence in software engineering, with a particular focus on transforming programming-language structures into natural-language knowledge.

The AI-assisted workflow is organized around four main stages:

### 01 — Source code understanding

Analyze source code and identify relevant software components, including classes, methods and functions.

### 02 — Context preparation

Prepare meaningful code information for the documentation generation process.

The objective is to provide the AI component with relevant technical context rather than relying on isolated or ambiguous inputs.

### 03 — Intelligent documentation generation

Leverage AI-powered natural language generation to transform technical code structures into understandable documentation.

The generated descriptions aim to communicate the responsibilities and purpose of software components.

### 04 — Interactive knowledge exploration

Allow developers to ask questions based on generated documentation, making technical knowledge more accessible and easier to navigate.

```mermaid
flowchart LR
    A[Source code] --> B[Code analysis]
    B --> C[Context preparation]
    C --> D[AI-powered generation]
    D --> E[Technical documentation]
    E --> F[Documentation-based Q&A]

    style A fill:#172554,stroke:#2563EB,color:#FFFFFF
    style B fill:#1E3A8A,stroke:#60A5FA,color:#FFFFFF
    style C fill:#1E40AF,stroke:#60A5FA,color:#FFFFFF
    style D fill:#6D28D9,stroke:#A78BFA,color:#FFFFFF
    style E fill:#DBEAFE,stroke:#2563EB,color:#172554
    style F fill:#EDE9FE,stroke:#7C3AED,color:#312E81
```

The project focuses on applied AI integration rather than training a language model from scratch.

---

## 🏗️ Architecture

CodeScribe follows a client-server architecture that separates IDE interaction from backend processing and AI-assisted documentation generation.

```mermaid
flowchart LR
    subgraph IDE["IntelliJ IDEA"]
        A[Developer]
        B[Kotlin Plugin]
        C[Source Code Analysis]
        A --> B
        B --> C
    end

    subgraph Backend["Python Backend"]
        D[REST API]
        E[Documentation Processing]
        F[AI Generation Component]
        D <--> E
        E <--> F
    end

    C -->|Code and context| D
    D -->|Generated documentation| B

    style IDE fill:#EFF6FF,stroke:#2563EB,color:#172554
    style Backend fill:#F5F3FF,stroke:#7C3AED,color:#312E81
```

### Architectural responsibilities

| Component | Responsibility |
|---|---|
| IntelliJ plugin | Developer interaction and IDE integration |
| Source code analysis | Extraction of relevant code information |
| REST API | Structured communication between the plugin and backend |
| Python backend | Coordination of documentation generation |
| AI component | Generation of natural-language technical explanations |
| Q&A module | Interactive exploration of generated documentation |

This separation of responsibilities makes it possible to evolve the AI backend independently of the IDE interface.

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| IDE plugin | Kotlin |
| Development environment | IntelliJ Platform |
| Backend | Python |
| Communication | REST API, JSON |
| Artificial intelligence | AI-assisted text generation |
| Language processing | Natural Language Processing |
| Developer tooling | JetBrains IntelliJ IDEA |
| Version control | Git |

---

## 💡 Engineering challenges

CodeScribe involved several technical challenges at the intersection of artificial intelligence and software engineering.

| Challenge | Engineering approach |
|---|---|
| Understanding complex source code | Extract relevant technical context from software components |
| Making AI outputs useful to developers | Focus generation on structured technical explanations |
| Integrating AI into an existing IDE | Develop a dedicated IntelliJ plugin using Kotlin |
| Connecting heterogeneous technologies | Establish REST communication between Kotlin and Python |
| Maintaining separation of responsibilities | Decouple IDE interaction from backend processing |
| Improving access to technical knowledge | Introduce documentation-based question answering |

The project demonstrates how AI can be integrated into an existing software development ecosystem to address a concrete engineering problem.

---

## 👩‍💻 My contribution

As part of my final-year engineering internship, I contributed to the design and development of CodeScribe across its AI, backend and IDE integration layers.

My responsibilities included:

- 🔍 **Source code analysis:** extracting relevant information about software classes and functions.
- 🤖 **Applied AI integration:** exploring and implementing AI-assisted technical documentation generation.
- 🧩 **IDE plugin development:** building an IntelliJ IDEA extension using Kotlin.
- ⚙️ **Backend development:** developing Python REST API endpoints for communication with the IDE plugin.
- 🔗 **System integration:** connecting source code analysis, backend processing and documentation generation.
- 💬 **Intelligent knowledge exploration:** implementing documentation-based question answering.
- 🛡️ **Software reliability:** working on API error handling, integration validation and application behavior.
- 📐 **Technical architecture:** organizing the solution around clear component responsibilities.

Through this project, I developed practical experience in applying artificial intelligence to developer productivity, software comprehension and knowledge automation.

---

## 🚀 Getting started

CodeScribe consists of two main components:

- A Kotlin-based IntelliJ IDEA plugin.
- A Python-based backend responsible for AI-assisted processing.

### Prerequisites

- IntelliJ IDEA
- A compatible Java Development Kit
- Python
- Git
- AI provider configuration, where required

### General setup

1. Clone the repository.
2. Configure the Python backend and install its required dependencies.
3. Configure the AI provider using local environment variables.
4. Start the backend REST service.
5. Open the IntelliJ plugin project.
6. Build and launch the plugin in a compatible IntelliJ development environment.
7. Open a source code project and explore the documentation generation features.

Never commit API keys, access tokens or sensitive configuration files.

<!--
Add verified installation commands, dependency versions
and environment variable names after reviewing the repository.
-->

---

## 🔮 Future perspectives

Potential improvements include:

- Retrieval-augmented generation (RAG).
- Semantic search across large codebases.
- Vector embeddings for contextual code retrieval.
- Multi-language source code support.
- Automatic documentation synchronization.
- AI-generated architecture diagrams.
- Automated evaluation of documentation quality.
- Local and open-source language model integration.
- Additional IDE integrations.

These directions explore how CodeScribe could evolve into a more comprehensive AI-powered software knowledge assistant.

---

## 🎓 Project context

| | Details |
|---|---|
| Project | CodeScribe |
| Type | Final-Year Engineering Project — PFE |
| Institution | ESPRIT — School of Engineering |
| Host company | Tritux Group |
| Duration | Six months |
| Period | February – August 2025 |
| Domain | Artificial Intelligence & Software Engineering |
| Developer | Molka Ghammam |

---

## 💭 My engineering perspective

I believe the true value of artificial intelligence in software engineering lies not simply in generating more code, but in making complex systems easier to understand, maintain and evolve.

CodeScribe reflects my interest in building intelligent tools that complement human expertise, reduce repetitive work and improve access to technical knowledge.

Through this project, I explored the intersection of artificial intelligence, developer experience and software architecture, with the objective of transforming AI capabilities into meaningful engineering solutions.

---

## ⚠️ Notice

CodeScribe was developed as part of a final-year engineering internship.

AI-generated documentation may contain inaccuracies and should be reviewed by developers before being used as an authoritative technical reference.

Source code confidentiality and AI provider data-handling policies must be considered before processing proprietary or sensitive software.

<!--
Add authorized screenshots and a demonstration video here.

![CodeScribe IntelliJ Plugin](docs/screenshots/plugin.png)
![AI Documentation Generation](docs/screenshots/documentation.png)
![Documentation Q&A](docs/screenshots/qa.png)
-->

---

<div align="center">

### CodeScribe

**Making code understandable. Making knowledge accessible.**

*At the intersection of Artificial Intelligence and Software Engineering.*

Developed by **Molka Ghammam**

[GitHub Profile](https://github.com/MolkaGhammam)

</div>
