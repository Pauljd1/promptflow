# 🔗 PromptFlow — Project Overview

> **PromptFlow is a visual AI workflow builder that lets users chain prompts together into reusable templates for content, proposals, planning, and business tasks.**

---

## 📌 Problem

People using AI repeat the same multi-step process manually — writing a prompt, copying the output, pasting it into the next prompt, refining, and repeating. This creates:

- Repetitive manual work across content, proposals, briefs, and planning
- Inconsistent outputs with no structured way to iterate
- Zero reusability — workflows live in clipboard history or nowhere at all
- No way to share useful prompt chains with others

**PromptFlow** solves this with a single visual, reusable, AI-first workflow builder where users create chained prompt workflows, run them step-by-step, and save them as templates.

---

## 👥 Target Users

| Persona                     | Use Cases                                                                         |
| --------------------------- | --------------------------------------------------------------------------------- |
| **Content Creator**         | YouTube scripts, blog posts, social content, content repurposing                  |
| **Freelancer**              | Proposals, client briefs, website briefs, follow-up questions, service planning   |
| **Founder / Indie Builder** | Startup ideas, landing page copy, product briefs, MVP planning, business research |
| **AI Power User**           | Save and reuse structured prompt workflows instead of starting from scratch       |

---

## 🧩 Features

### A. Workflows

The core object in PromptFlow. Each workflow is a connected graph of nodes defining a multi-step AI process.

**Routes:**

- `/workflows` — list all workflows
- `/workflows/[id]` — view/edit a single workflow

**User Actions:** create, edit, rename, delete, save, duplicate, favorite, run

---

### B. Node Types (MVP)

| Node          | Purpose                                                                              | Config                                   |
| ------------- | ------------------------------------------------------------------------------------ | ---------------------------------------- |
| **📥 Input**  | Defines starting values (topic, audience, business name, etc.)                       | `fields: Field[]`                        |
| **🤖 Prompt** | Sends a prompt to the AI model with variable injection (`{{topic}}`, `{{audience}}`) | `promptTemplate`, `model`, `temperature` |
| **🔀 Merge**  | Combines outputs from upstream nodes into one structured object                      | `mode: "concat" \| "object"`             |
| **📤 Output** | Displays the final generated result                                                  | `format: "text" \| "markdown"`           |

**Planned (post-MVP):** condition, transform, file input, image generation

---

### C. Templates

A curated library of prebuilt workflows users can duplicate and customize.

**Launch Templates:**

1. Freelance Proposal Generator
2. YouTube Script Generator
3. Blog Post Generator
4. Startup Idea Generator
5. Website Brief & Mockup Generator

---

### D. Workflow Builder

A visual node-based editor — the main product experience.

**Core capabilities:** add nodes, drag to position, connect nodes via edges, remove nodes, edit node content inline, save, and run.

---

### E. Workflow Execution

Running a workflow from the builder:

1. Validate the graph (check for cycles, missing connections, empty prompts)
2. Topologically sort nodes
3. Execute in order, injecting variables from upstream outputs
4. Pass each node's output to downstream consumers
5. Return the final output

**MVP Constraints:** sequential or simple DAG execution, no loops, no advanced branching, text in/text out only, single AI provider.

---

### F. Additional Features

- **Search** — filter workflows/templates by title, description, tags, use case
- **Auth** — email/password + GitHub OAuth via NextAuth v5
- **Favorites & Recents** — quick access to important workflows
- **Workflow History** — previous versions and run history
- **Sharing** — public shareable workflow links
- **Export** — download workflow as JSON
- **Dark Mode** — default theme, with light mode option

---

### G. AI Integration

AI is the core product, not an add-on.

**MVP:**

- Prompt execution via OpenAI `gpt-5-nano`
- Variable interpolation (`{{variable}}` syntax)
- Multi-step prompt chaining with output forwarding

**Planned Enhancements:**

- AI workflow suggestions (generate a workflow from plain English)
- Prompt improvement suggestions
- Output refinement and iteration
- Auto-generated titles/descriptions

---

## 🗄️ Data Models (Prisma)

```prisma
// ─── Authentication ──────────────────────────────────────────

model User {
  id                    String    @id @default(cuid())
  name                  String?
  email                 String    @unique
  emailVerified         DateTime?
  image                 String?
  isPro                 Boolean   @default(false)
  stripeCustomerId      String?   @unique
  stripeSubscriptionId  String?   @unique

  workflows    Workflow[]
  workflowRuns WorkflowRun[]
  accounts     Account[]
  sessions     Session[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

// NextAuth required models (Account, Session, VerificationToken)
// omitted for brevity — see NextAuth Prisma adapter docs

// ─── Workflows ───────────────────────────────────────────────

model Workflow {
  id          String   @id @default(cuid())
  userId      String
  title       String
  description String?
  isFavorite  Boolean  @default(false)
  isTemplate  Boolean  @default(false)
  isPublic    Boolean  @default(false)

  user  User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  nodes Node[]
  edges Edge[]
  runs  WorkflowRun[]
  tags  WorkflowTag[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
}

// ─── Nodes & Edges ───────────────────────────────────────────

enum NodeType {
  INPUT
  PROMPT
  MERGE
  OUTPUT
}

model Node {
  id         String   @id @default(cuid())
  workflowId String
  type       NodeType
  title      String
  config     Json     @default("{}")  // See config examples below
  positionX  Float    @default(0)
  positionY  Float    @default(0)

  workflow    Workflow  @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  nodeRuns    NodeRun[]
  sourceEdges Edge[]   @relation("SourceNode")
  targetEdges Edge[]   @relation("TargetNode")

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([workflowId])
}

model Edge {
  id           String @id @default(cuid())
  workflowId   String
  sourceNodeId String
  targetNodeId String

  workflow   Workflow @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  sourceNode Node     @relation("SourceNode", fields: [sourceNodeId], references: [id], onDelete: Cascade)
  targetNode Node     @relation("TargetNode", fields: [targetNodeId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())

  @@unique([workflowId, sourceNodeId, targetNodeId])
  @@index([workflowId])
}

// ─── Execution ───────────────────────────────────────────────

enum RunStatus {
  PENDING
  RUNNING
  COMPLETED
  FAILED
}

model WorkflowRun {
  id          String    @id @default(cuid())
  workflowId  String
  userId      String
  status      RunStatus @default(PENDING)
  finalOutput String?   @db.Text

  workflow Workflow  @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  user     User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  nodeRuns NodeRun[]

  createdAt DateTime @default(now())

  @@index([workflowId])
  @@index([userId])
}

model NodeRun {
  id            String    @id @default(cuid())
  workflowRunId String
  nodeId        String
  status        RunStatus @default(PENDING)
  inputData     Json?
  outputData    Json?
  errorMessage  String?

  workflowRun WorkflowRun @relation(fields: [workflowRunId], references: [id], onDelete: Cascade)
  node        Node         @relation(fields: [nodeId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())

  @@index([workflowRunId])
}

// ─── Tags ────────────────────────────────────────────────────

model Tag {
  id        String        @id @default(cuid())
  name      String        @unique
  workflows WorkflowTag[]
}

model WorkflowTag {
  workflowId String
  tagId      String

  workflow Workflow @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  tag      Tag      @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([workflowId, tagId])
}
```

### Node Config Examples

```jsonc
// INPUT node
{
  "fields": [
    { "name": "topic", "label": "Topic", "type": "text", "required": true },
    { "name": "audience", "label": "Target Audience", "type": "text", "required": false }
  ]
}

// PROMPT node
{
  "promptTemplate": "Write a blog outline about {{topic}} for {{audience}}.",
  "model": "gpt-5-nano",
  "temperature": 0.7
}

// MERGE node
{
  "mode": "concat"  // "concat" | "object"
}

// OUTPUT node
{
  "format": "markdown"  // "text" | "markdown"
}
```

---

## 🏗️ Architecture

### High-Level System Flow

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│   Client     │────▶│  Next.js API      │────▶│  Neon        │
│   (React)    │◀────│  Routes           │◀────│  PostgreSQL  │
│              │     │                    │     └─────────────┘
│  React Flow  │     │  NextAuth v5       │
│  shadcn/ui   │     │  Prisma ORM        │     ┌─────────────┐
│  Tailwind v4 │     │  Execution Engine  │────▶│  OpenAI API  │
└─────────────┘     └──────────────────┘     │  gpt-5-nano  │
                                               └─────────────┘
```

### Workflow Execution Flow

```
  User clicks "Run"
        │
        ▼
  ┌─────────────┐
  │  Validate    │  Check graph integrity, required fields
  │  Workflow    │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  Topological │  Determine execution order
  │  Sort        │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  Execute     │  For each node in order:
  │  Nodes       │  1. Resolve input variables
  │  (loop)      │  2. Run node logic (API call, merge, etc.)
  └──────┬──────┘  3. Store output, pass to downstream
         │
         ▼
  ┌─────────────┐
  │  Return      │  Display final output in Output node
  │  Result      │
  └─────────────┘
```

---

## 🛠️ Tech Stack

| Layer           | Technology                  | Notes                                      |
| --------------- | --------------------------- | ------------------------------------------ |
| **Framework**   | Next.js 16 / React 19       | SSR + API routes, single repo              |
| **Language**    | TypeScript                  | End-to-end type safety                     |
| **Database**    | Neon PostgreSQL             | Serverless Postgres                        |
| **ORM**         | Prisma 7                    | Migrations only — never use `db push`      |
| **Cache**       | Redis                       | Execution state, rate limiting (if needed) |
| **Auth**        | NextAuth v5                 | Email/password + GitHub OAuth              |
| **AI**          | OpenAI `gpt-5-nano`         | MVP model                                  |
| **Workflow UI** | React Flow                  | Node-based visual editor                   |
| **Styling**     | Tailwind CSS v4 + shadcn/ui | Dark mode default                          |
| **Infra**       | Cloudflare                  | Hosting & edge                             |
| **Email**       | Resend                      | Transactional emails                       |

### Key Links

- Next.js — https://nextjs.org/docs
- Prisma — https://www.prisma.io/docs
- NextAuth — https://authjs.dev
- React Flow — https://reactflow.dev
- shadcn/ui — https://ui.shadcn.com
- Neon — https://neon.tech/docs
- OpenAI API — https://platform.openai.com/docs
- Tailwind CSS v4 — https://tailwindcss.com/docs
- Resend — https://resend.com/docs

---

## 💰 Monetization

Freemium model with a Pro tier.

|                  | **Free**        | **Pro** ($8/mo · $72/yr) |
| ---------------- | --------------- | ------------------------ |
| Workflows        | Limited         | Unlimited                |
| Monthly runs     | Limited         | Unlimited                |
| Node types       | Core set        | Core + advanced (future) |
| Templates        | Starter library | Full library             |
| Search           | Basic           | Full                     |
| Run history      | —               | ✓                        |
| Public sharing   | —               | ✓                        |
| JSON export      | —               | ✓                        |
| AI suggestions   | —               | ✓                        |
| Priority support | —               | ✓                        |

> During development, all features are unlocked for all users.

Payment processing via **Stripe** — tracked on the User model with `stripeCustomerId` and `stripeSubscriptionId`.

---

## 🎨 UI/UX Guidelines

### Design Principles

- Modern, minimal, AI-first aesthetic
- Dark mode by default, light mode optional
- Clean typography with generous whitespace
- Subtle borders and shadows
- Reference: Notion, Linear, Raycast, n8n, Langflow

### Layout

```
┌──────────┬───────────────────────────────────────┐
│          │                                       │
│ Sidebar  │           Main Content                │
│          │                                       │
│ Workflows│  Dashboard: workflow cards, templates  │
│ Templates│  Builder:   canvas + inspector panel   │
│ Favorites│                                       │
│ Recent   │                                       │
│ Settings │                                       │
│          │                                       │
└──────────┴───────────────────────────────────────┘
```

- Collapsible sidebar (becomes drawer on mobile)
- Desktop-first, mobile-usable
- Workflow builder optimized for tablet/desktop

### Micro-interactions

- Smooth transitions on all state changes
- Hover states on interactive elements
- Toast notifications for save/run/error
- Loading skeletons for async content
- Running-state indicators on nodes during execution
- Success/error state visualization per node

---

## 🚀 Example: Website Brief Generator

A real-world workflow demonstrating PromptFlow's value beyond developers.

**Input fields:** business name, business type, audience, website goal, services

**Workflow steps:**

1. **📥 Input** — Collect business details
2. **🤖 Prompt** — Generate website brief from inputs
3. **🤖 Prompt** — Generate page structure from brief
4. **🤖 Prompt** — Generate feature list
5. **🤖 Prompt** — Generate design direction
6. **🤖 Prompt** — Generate mockup prompt (for image AI)
7. **🔀 Merge** — Combine all outputs
8. **📤 Output** — Display full website plan

This shows PromptFlow is useful for freelancers, agencies, and business users — not just developers.

---

## 📋 Development Notes

- **Migrations only** — never use `prisma db push`. Create proper migrations with `prisma migrate dev` and run them in both dev and prod.
- **Fetch latest Prisma docs** — Prisma 7 may have breaking changes from earlier versions.
- **Sequential MVP** — keep execution simple (topological sort, no loops or branching) before adding complexity.
- **One AI provider** — OpenAI only for launch. Abstract the provider interface for future expansion.
