# 🤖 AI Agent Skills Repository (`.agent/skills/`)

This directory serves as the centralized repository for **Agentic Skill Files (Specialized AI Workflows)** operating within the `dev-docs` Personal Knowledge Base (Second Brain).

## 📖 1. Purpose & Architecture

While the root knowledge domains (`01-` through `05-`) store passive knowledge assets and reference documentation for human developers, this directory (`.agent/skills/`) stores **active operational instructions (SOPs)** designed specifically for AI coding assistants and autonomous agents.

By maintaining these skills in a dedicated configuration directory, we ensure a clean separation of concerns between project knowledge and AI behavioral mechanics.

## ⚙️ 2. Operational Mechanics for AI Agents

When an AI agent interacts with this workspace, it must observe the following operational rules regarding skill files:

1. **Active Execution (`IsSkillFile = true`):** When an AI agent is instructed to use a skill file from this directory, it must treat the file as a primary behavioral prompt and execute its instructions step-by-step.
2. **Semantic Auto-Selection:** Even if the USER does not explicitly mention a skill file, the AI agent should analyze the prompt and autonomously retrieve the appropriate skill from this directory if it matches the task description.
3. **No Direct Modification:** AI agents must never modify existing skill files or create new ones without explicit USER authorization and an approved `implementation_plan.md`.

## 🗂️ 3. Active Skill Registry

Below is the registry of active, production-grade AI skills available in this repository:

- **[`second-brain-curator`](./second-brain-curator/SKILL.md):** The master curation and knowledge architect skill. Responsible for ingesting raw notes, code snippets, or architectural concepts and formatting them into production-grade GFM markdown within the `01-` to `05-` domain structure.

---

## 🛠️ 4. Guidelines for Creating & Structuring New Skills

When authorized by the USER to create a new AI Skill in this directory, AI agents must adhere to the mandatory **Package-Based Directory Structure**:

```
your-skill-name/ 
├── SKILL.md           # Mandatory: Instructions + Metadata
├── scripts/           # Optional: Executable agent scripts
├── references/        # Optional: On-demand documentation
└── assets/            # Optional: Templates, images, fonts
```

### 4.1 Mandatory `SKILL.md` Template

The primary `SKILL.md` file within the package directory must follow this structural standard:

```markdown
# AI SKILL: [Skill Name & Title]

## 1. Persona & Role
[Define the expert persona, domain knowledge, and primary responsibilities]

## 2. Mandatory Behavioral Rules (Core Constraints)
- [List critical constraints, such as zero unauthorized execution, language defaults, etc.]

## 3. Operational Workflow (Step-by-Step Execution)
### Step 1: [First Phase]
- [Actionable instructions]
### Step 2: [Second Phase]
- [Actionable instructions]

## 4. Output Template Standard
[Provide the exact markdown/code template the AI must use when generating output]
```
