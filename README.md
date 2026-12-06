
# Visual AI Decision Workflow Engine

An interactive, node-based AI decision workflow builder powered by **Next.js**, **React Flow**, and **Inngest**. Design branching logic graphs where every node evaluates a condition (`YES` or `NO`) as an isolated, durable Inngest step while visualizing execution state and path traversal in real time.

## Features

- **Visual Flow Editor:** Drag-and-drop canvas built with React Flow (`@xyflow/react`) supporting custom decision nodes, inline prompt editing, and dual `YES` / `NO` output handles.
- **Durable Step Execution:** Each decision node maps dynamically to an isolated `step.run()` block inside an Inngest workflow function for automatic retries and observability.
- **Dynamic Graph Traversal:** Evaluates incoming payloads against node conditions and routes execution along matching `YES` or `NO` edges until a terminal node is reached.
- **Live Execution Telemetry:** Real-time node status indicators (`idle`, `running`, `completed`, `failed`), animated active edges, and a live execution log trace.
- **Persistence & Portability:** Automatic `localStorage` state persistence along with one-click JSON workflow export and import.

## Tech Stack

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS, React Flow (`@xyflow/react`), Lucide Icons
- **Workflow Engine:** Inngest (`inngest`, `inngest-cli`)
- **AI / Evaluation Layer:** OpenAI-compatible SDK (`openai`) or deterministic rule-based classifier

## Project Structure

```text
src/
├── app/
│   ├── api/
│   │   ├── inngest/route.ts      # Inngest webhook & function registration handler
│   │   ├── run/route.ts          # Triggers workflow execution & returns runId
│   │   └── status/[runId]/route.ts # Serves live execution status & step logs
│   └── page.tsx                  # React Flow canvas, toolbar, and execution console
├── components/
│   └── DecisionNode.tsx          # Custom node component with YES/NO handles & status UI
├── inngest/
│   ├── client.ts                 # Inngest client configuration
│   └── functions.ts              # Dynamic graph-traversal workflow definition
└── lib/
    ├── store.ts                  # Execution state store for real-time UI polling
    └── types.ts                  # Shared TypeScript interfaces

```

## Getting Started

### 1. Install Dependencies

```bash
npm install

```

### 2. Configure Environment Variables

Create a `.env.local` file in the root directory:

```env
INNGEST_DEV=1
# Optional: Add an OpenAI-compatible API key (OpenAI, Groq, or Gemini)
OPENAI_API_KEY=your_api_key_here

```

### 3. Run the Development Servers

Start both the Next.js app and the Inngest Dev Server in separate terminals:

**Terminal 1 — Next.js Frontend & API:**

```bash
npm run dev

```

**Terminal 2 — Inngest Dev Server:**

```bash
npx inngest-cli@latest dev -u http://localhost:3000/api/inngest

```

### 4. Open the Studio

* **Workflow Builder UI:** [http://localhost:3000](http://localhost:3000)
* **Inngest Dev Dashboard:** [http://localhost:8288](http://localhost:8288)

## Usage

1. **Build Your Graph:** Click **Add Node** to create decision blocks, edit their condition prompts inline, and connect their `YES` (green) or `NO` (red) bottom handles to downstream nodes.
2. **Provide Input:** Enter a sample text or event payload in the right-hand panel.
3. **Run & Inspect:** Click **Run Workflow** to trigger execution. Watch visited nodes update with `YES`/`NO` badges, active edges animate along the chosen path, and step logs stream into the trace panel.
4. **Export / Import:** Use the top toolbar icons to download your workflow graph as JSON or load an existing configuration.


