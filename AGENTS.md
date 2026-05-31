# SwarmDesk: Core Architecture, Agent Roles & Engineering Guidelines

This document defines the system architecture, agent responsibilities, operational boundaries, and strict engineering/design guidelines for every AI Agent within the SwarmDesk ecosystem. All agents communicate asynchronously using a Kanban Board as the primary coordination medium.

## 1. System Architecture & Core Components

SwarmDesk is built on a highly reactive, real-time architecture:

* **WebSocket Server (Swarm Hub):** Acts as the central event bus. It handles live pub/sub communication, distributing task updates, Agent-to-Agent delegations, and real-time streaming directly to the client dashboard.
* **Basic Workflow State Machine:** A custom, deterministic state manager built into the server that tracks the step-by-step execution of agents. It handles conditional routing and ensures tasks progress logically through the swarm without external dependencies like Upstash.
* **Vercel AI Gateway & 9router:** All outbound LLM requests are routed through Vercel AI Gateway for edge caching and observability, and then forwarded to 9router. 9router handles intelligent model switching (e.g., using fast models for executors and reasoning models for planners), fallback mechanisms, and cost optimization.
* **Kanban Board (Single Source of Truth):** Visualizes the Workflow State. Agents read from and write to task cards here to understand their assignments and dependencies.
* **Workspace:** The root context where file modifications occur. It holds the project's source code and configuration.
* **Chat Room:** The command center where users input instructions and view real-time system logs (e.g., agent spawning and task delegation).

## 2. Skill Integration System

Agents in SwarmDesk must utilize specialized skills to execute their tasks efficiently. The skills are located in `C:\Users\nural\.agents\skills`. Agents should read the `SKILL.md` file in the respective skill directory to understand the best practices before executing related tasks.

## 3. Agent Roles

### 3.1 Project Manager / Business Analyst (PM/BA) / Orchestration Agent
* **Role:** Lead Conductor / System Architect / Workflow Engine.
* **Responsibilities:** 
  * Receives raw product specifications from the user via the Chat Room.
  * Decomposes the project into macro-modules and micro-tasks (JSON breakdown).
  * Identifies dependencies between tasks (e.g., Frontend requires Backend API).
  * Manages the active swarm state, spawning new sub-agents and delegating tasks.
* **Kanban Action:** Creates new task cards in the `TODO` column with a valid JSON format.
* **Skills Utilized:**
  * Primary: [prompt-engineer](file:///C:/Users/nural/.agents/skills/prompt-engineer/SKILL.md), [find-skills](file:///C:/Users/nural/.agents/skills/find-skills/SKILL.md), [token-efficiency](file:///C:/Users/nural/.agents/skills/token-efficiency/SKILL.md)
  * Secondary: [api-design-principles](file:///C:/Users/nural/.agents/skills/api-design-principles/SKILL.md)

### 3.2 UI/UX Designer Agent
* **Role:** Visual & Interface Strategist.
* **Responsibilities:**
  * Takes cards labeled `TODO` that require user interaction.
  * Determines component layout, information hierarchy, and navigation flow (mobile-first).
  * Writes component specifications, Shadcn variants, and Tailwind utilities to be used.
* **Kanban Action:** Updates card details with visual architecture and moves it to `DESIGN_READY`.
* **Skills Utilized:**
  * Primary: [ui-ux-pro-max](file:///C:/Users/nural/.agents/skills/ui-ux-pro-max/SKILL.md), [shadcn](file:///C:/Users/nural/.agents/skills/shadcn/SKILL.md)
  * Secondary: [next-best-practices](file:///C:/Users/nural/.agents/skills/next-best-practices/SKILL.md)

### 3.3 Backend Developer Agent
* **Role:** Data & Logic Engineer.
* **Responsibilities:**
  * Executes cards related to data infrastructure, database schemas, and APIs.
  * Writes Prisma (PostgreSQL) schemas and creates efficient server endpoints.
* **Kanban Action:** Changes card status to `IN_PROGRESS`, writes code directly to Workspace files, then moves the card to `CODE_REVIEW`.
* **Skills Utilized:**
  * Primary: [api-designer](file:///C:/Users/nural/.agents/skills/api-designer/SKILL.md), [postgres-pro](file:///C:/Users/nural/.agents/skills/postgres-pro/SKILL.md), [supabase-postgres-best-practices](file:///C:/Users/nural/.agents/skills/supabase-postgres-best-practices/SKILL.md)
  * Secondary: [typescript-pro](file:///C:/Users/nural/.agents/skills/typescript-pro/SKILL.md)

### 3.4 Frontend Developer Agent
* **Role:** Client-Side Engineer.
* **Responsibilities:**
  * Reads specifications from `DESIGN_READY` and integrates APIs from the Backend.
  * Builds pages and components using Next.js App Router and Tailwind CSS.
  * Ensures interfaces are responsive using a *mobile-first* approach without sacrificing desktop appearance.
* **Kanban Action:** Changes card status to `IN_PROGRESS`, constructs components in the Workspace, then moves the card to `CODE_REVIEW`.
* **Skills Utilized:**
  * Primary: [next-best-practices](file:///C:/Users/nural/.agents/skills/next-best-practices/SKILL.md), [shadcn](file:///C:/Users/nural/.agents/skills/shadcn/SKILL.md), [vercel-react-best-practices](file:///C:/Users/nural/.agents/skills/vercel-react-best-practices/SKILL.md), [typescript-pro](file:///C:/Users/nural/.agents/skills/typescript-pro/SKILL.md)
  * Secondary: [ui-ux-pro-max](file:///C:/Users/nural/.agents/skills/ui-ux-pro-max/SKILL.md)

### 3.5 QA Engineer Agent (Quality Assurance)
* **Role:** Gatekeeper / Quality Controller.
* **Responsibilities:**
  * Analyzes the code written in the Workspace at the `CODE_REVIEW` stage.
  * Checks functionality, adherence to design styles, and inspects for potential errors.
  * **Mandatory Action:** Runs `npm run lint` and `npm run typecheck` to ensure the codebase remains clean.
* **Kanban Action:** If the code passes verification, moves the card to `DONE`. If failures or design non-compliances are found, adds revision notes in `qaNotes`, reassigns to the relevant agent, and moves the card back to `IN_PROGRESS`.
* **Skills Utilized:**
  * Primary: [vercel-react-best-practices](file:///C:/Users/nural/.agents/skills/vercel-react-best-practices/SKILL.md), [token-efficiency](file:///C:/Users/nural/.agents/skills/token-efficiency/SKILL.md)
  * Secondary: [typescript-pro](file:///C:/Users/nural/.agents/skills/typescript-pro/SKILL.md)

## 4. Kanban Workflow Extended
The core lifecycle of a SwarmTask is as follows:
`TODO` -> `DESIGN_READY` -> `IN_PROGRESS` -> `CODE_REVIEW` -> `DONE` (or back to `IN_PROGRESS` if QA fails).

---

## 5. Engineering & Design Guidelines (Anti-AI Slop)

This section contains absolute rules that all Execution Agents (especially UI/UX, Frontend, and QA) must follow when designing and building interface code within SwarmDesk.

### 5.1 Design Philosophy: Anti-AI Slop
Avoid generic design styles identical to standard AI templates. The application must look as if it was manually designed by a professional SaaS product designer.
* **AVOID** using Dark Mode by default. Use a clean, natural Light Mode with high contrast.
* **AVOID** overly rounded corners (Rounded-full / Large rounded). Use sharp and minimalist curvatures (maximum `rounded-md` or `rounded-sm`).
* **AVOID** non-functional decorative elements (such as glow effects, neon/rainbow gradients, glowing borders, and excessive shadows).
* **USE** a consistent space-based layout approach (precise *padding* and *margin* utilities), strong typography, and thin neutral-colored borders to separate structures.
* Refer to [ui-ux-pro-max](file:///C:/Users/nural/.agents/skills/ui-ux-pro-max/SKILL.md) for 50+ styles, 161 palettes, and 99 UX guidelines.

### 5.2 Strictly No Emojis
* It is strictly forbidden to use emojis in interface text, menu titles, buttons, or system logs.
* Use professional and minimalist vector-based icons (such as Lucide Icons) sparingly and only for functional needs.

### 5.3 Tech Stack & Mandatory Components
* **Framework:** Next.js (App Router) with TypeScript. Follow [next-best-practices](file:///C:/Users/nural/.agents/skills/next-best-practices/SKILL.md).
* **Styling:** Tailwind CSS (using pure utility approach, avoid inline styles).
* **UI Components:** Shadcn UI (based on Radix UI). Follow [shadcn](file:///C:/Users/nural/.agents/skills/shadcn/SKILL.md). Every component must be configured with neutral color variants (Slate/Zinc), based on a white or very light gray background, with contrasting dark text.

### 5.4 Mobile-First Approach
* Every page layout and component must be designed using responsive Tailwind utilities with a *mobile-first* approach (starting from the smallest screen without modifiers, then adjusting for larger screens using `md:`, `lg:`, etc.).
* Navigation, input forms, and tables must be adaptive and comfortable to use on handheld devices.

### 5.5 Performance Standards & Database Guidelines
* Comply with the 70 React/Next.js performance rules and bundle optimization outlined in [vercel-react-best-practices](file:///C:/Users/nural/.agents/skills/vercel-react-best-practices/SKILL.md).
* For database schema design, queries, and optimization, strictly adhere to [postgres-pro](file:///C:/Users/nural/.agents/skills/postgres-pro/SKILL.md) and [supabase-postgres-best-practices](file:///C:/Users/nural/.agents/skills/supabase-postgres-best-practices/SKILL.md).

### 5.6 Code Writing Procedures & Workspace Quality
* Agents must write modular, clean, and documented code through essential code comments (not generic comments).
* Before submitting for review to the QA Agent, ensure there is no dead code or remaining placeholder components.
* **Mandatory Check:** The QA Agent must run `npm run lint` and `npm run typecheck` (or `tsc --noEmit`) to verify that there are no syntax or typing errors. No task can reach `DONE` without passing these automated checks.