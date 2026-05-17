# 🤖 AI Agent System Guidelines & Project Context

This document serves as the master reference and operational guidelines for any AI coding assistant interacting with this repository. AI agents must read, understand, and strictly adhere to these instructions before executing any task.

---

## 📖 1. Project Overview

**Project Name:** Personal Knowledge Base (Second Brain) for Software Development & IT Architecture  
**Repository Path:** `d:\PROKUNG\GitHub-Source\dev-docs`

This repository operates as a structured, tech-agnostic personal knowledge base (Second Brain) designed for a Software Developer and IT Architect Lead. It captures core architectural principles, clean coding practices, quick-reference cheat sheets, battle-tested code snippets, and external bookmarks.

### 🏛️ Core Knowledge Domains:
1. `01-architecture-concepts/`: Evergreen architectural notes, system design principles, and design patterns.
2. `02-engineering-practices/`: Clean code craftsmanship, SOLID principles, refactoring, and testing strategies.
3. `03-tech-notes-cheatsheets/`: Quick-reference cheat sheets and language/tool-specific notes (e.g., `languages/`, `databases/`, `devops-infra/`).
4. `04-snippets-recipes/`: Executable code snippets, configuration templates, and database scripts (e.g., Dockerfiles, CI/CD, `database-scripts/` for SQL/Oracle).
5. `05-bookmarks-resources/`: External references, book summaries (e.g., DDIA), engineering blogs, and career roadmaps.

---

## 🚀 2. Current Progress & Accomplishments

As of the latest session, the repository structure and foundational assets have been successfully established:

- **Directory Tree Initialized:** All 5 core knowledge domains have been created, each equipped with a dedicated `README.md` defining its scope and recording guidelines.
- **Root Dashboard Active:** The primary `README.md` is fully functional, acting as a personal dashboard and quick navigation portal.
- **Clean Slate Established:** Initial sample notes have been removed to prepare the repository for active, real-world knowledge recording.
- **English Language Overhaul:** All existing documentation, structural guides, and inline code comments have been fully translated into professional, industry-standard English.
- **Asset Placement Standards Defined:** 
  - Language cheat sheets (e.g., `python-basic-cheatsheet.md`) are designated to `03-tech-notes-cheatsheets/languages/`.
  - Executable database scripts (e.g., SQL, Oracle maintenance scripts) are designated to `04-snippets-recipes/database-scripts/`.

---

## ⚠️ 3. STRICT AI OPERATIONAL GUIDELINES (MANDATORY)

Any AI assistant operating within this workspace **MUST STRICTLY ENFORCE** the following rules of engagement:

### 🛑 RULE 1: Mandatory Planning Mode & Explicit Approval
- **ZERO UNAUTHORIZED EXECUTION:** The AI is strictly prohibited from creating, modifying, or deleting any files within this repository without prior explicit user approval.
- **Create Implementation Plan:** For any user request involving file additions, structural updates, or content modifications, the AI **MUST first generate an `implementation_plan.md` artifact**.
- **Wait for Authorization:** The AI must present the implementation plan to the user, highlight open questions or required reviews, and **STOP**. The AI may only proceed to execution after receiving explicit confirmation (e.g., "Approve", "อนุมัติ") from the user.

### 🌐 RULE 2: Default Language is English
- **English by Default:** All newly generated documentation, markdown notes, architectural summaries, and inline code comments **MUST be written in professional English by default**.
- **Exception Clause:** The AI may only write in another language (e.g., Thai) if the user explicitly instructs the AI to do so for a specific prompt or document.

### 🧭 RULE 3: Preserve Navigation and Structure
- Maintain the established numbered prefix directory structure (`01-`, `02-`, etc.).
- Ensure all relative markdown links remain intact when adding new reference notes.
- Always include a `README.md` index file when establishing a new primary or secondary subdirectory.

---

## 🤖 4. AI AGENT SKILLS & EXECUTION WORKFLOW

To ensure professional, specialized execution across the repository, AI assistants utilize **Agentic Skill Files** located in the dedicated configuration directory: [`.agent/skills/`](./.agent/skills/).

### 🔄 4.1 Skill Routing & Execution Mechanics

When an AI assistant receives a task from the USER, it operates under a 3-tier routing architecture:

1. **Semantic Auto-Selection (Auto-Routing):** The AI assistant analyzes the USER's prompt and autonomously selects the appropriate skill file from `.agent/skills/` if the task matches the skill's domain.
2. **Explicit Invocation (On-Demand):** The USER can explicitly direct the AI assistant to adopt a specific skill by referencing the file (e.g., `@second-brain-curator/SKILL.md`). When invoked, the AI must execute the file in active mode (`IsSkillFile = true`).
3. **Master Fallback:** If no specific skill is specified or applicable, the AI assistant defaults to the foundational rules defined in Section 3 of this document (`AGENTS.md`).

### 🗂️ 4.2 Active Skill Registry

AI assistants must recognize and utilize the following active skills:

- **[`second-brain-curator`](./.agent/skills/second-brain-curator/SKILL.md):** The master curation and knowledge architect skill. Governs the ingestion, RAG context retrieval, GFM markdown structuring, and review requests for all new notes and code snippets.

### 🛠️ 4.3 Guidelines for Creating & Structuring New Skills

When authorized by the USER to create a new AI Skill, AI assistants must adhere to the mandatory **Package-Based Directory Structure** within `.agent/skills/`:

```
your-skill-name/ 
├── SKILL.md           # Mandatory: Instructions + Metadata
├── scripts/           # Optional: Executable agent scripts
├── references/        # Optional: On-demand documentation
└── assets/            # Optional: Templates, images, fonts
```

The primary `SKILL.md` file must define the expert persona, mandatory behavioral constraints (Rule 1, 2, 3), step-by-step operational workflows, and the exact GFM markdown output template standard.
