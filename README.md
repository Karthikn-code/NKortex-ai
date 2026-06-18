# 🌌 NKortex AI — The Future of Intelligence

NKortex AI is a state-of-the-art AI assistant and workspace platform featuring a stunning, immersive 3D landing page and a feature-rich chat environment. Built using **Next.js 16**, **React 19**, **Prisma**, **Three.js**, and **Tailwind CSS v4**, the application balances high-end web aesthetics with a powerful, deterministic hybrid AI orchestrator.

NKortex AI parses user intents, connects to external search services (e.g., the Adzuna API) for real-time jobs and internships, translates criteria dynamically, matches candidate skill-sets, and communicates natively with Google Gemini models through custom system prompting and ultra-fast character-based response streaming.

---

## 🚀 Key Features

*   **✨ Immersive 3D Experience:** A beautiful, responsive landing page equipped with a Three.js canvas using React Three Fiber and `@react-three/drei` for real-time rendering, layered with glassmorphic cards, custom canvas transitions, and Framer Motion micro-animations.
*   **🧠 Hybrid AI Brain (Gemini):** Integrates Vercel's AI core to communicate with Gemini models. Features smart fallback logic (tries `gemini-2.5-flash` and falls back automatically to `gemini-1.5-flash-latest`) and traffic/rate-limit resilience.
*   **📡 Robust Offline Fallback Mode:** Operates beautifully even without api keys or network access, activating a local deterministic parsing layer that formats mocked results and displays system diagnostics.
*   **🔍 AI Job & Internship Assistant:** Dynamic intent parsing that reads user queries for internships or opportunities, maps locations globally, predicts matching skills, and serves real-time openings.
*   **💾 Persistent Short-Term Memory:** Implements conversation histories saved directly in SQLite via Prisma. Sessions can be created, loaded, and bookmarked dynamically.
*   **🛠️ Feature-Rich Workspace UI:** 
    *   **Model Selector:** Toggle between *NKortex Pro*, *NKortex Lite*, and *Research Hub* personas.
    *   **Bookmarks:** Instantly bookmark key messages in a conversation thread.
    *   **Conversation Downloader:** Export entire chats into clean text files.
    *   **Markdown Support:** Full markdown rendering (bold, lists, tables, pre/code blocks) via `markdown-it`.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Engine** | Next.js 16 (App Router), React 19, TypeScript |
| **Database & ORM** | Prisma Client, SQLite, Mongoose (MongoDB Adapter) |
| **AI Integration** | Vercel AI SDK, Google Gemini REST API |
| **3D Rendering** | Three.js, React Three Fiber (`@react-three/fiber`), `@react-three/drei` |
| **Styling & Animation** | Tailwind CSS v4, PostCSS, Framer Motion |
| **Utilities** | Lucide React (Icons), `markdown-it` (Markdown parser), Axios, `node-cron` |

---

## 📁 Core Directory Structure

```filepath
nkortex-ai/
├── prisma/
│   ├── dev.db               # Local SQLite Database (Git ignored)
│   └── schema.prisma        # Prisma Database Schema (User, Internship, Bookmark, etc.)
├── src/
│   ├── app/
│   │   ├── admin/           # Admin Dashboard interface
│   │   ├── api/chat/        # AI & Job search orchestrator API route
│   │   ├── chat/            # Core Chat workspace application page
│   │   ├── login/           # Authentication portal
│   │   └── page.tsx         # Modern 3D Hero landing page
│   ├── components/
│   │   ├── AIChatModel.tsx  # Interactive 3D component inside the chat workspace
│   │   ├── ChatInterface.tsx# Chat timeline, inputs, model dropdowns, and buttons
│   │   ├── Landing3DScene.tsx# Main landing page 3D Canvas element
│   │   ├── Navbar.tsx       # Glassmorphic responsive top navigation bar
│   │   └── Sidebar.tsx      # Sidebar navigation for chat sessions and account details
│   ├── context/
│   │   └── ChatContext.tsx  # React Context managing chat state, sessions, and bookmarks
│   └── lib/
│       ├── AgentLogic.ts    # Deterministic NLP parser, skill mapping, and score calculators
│       ├── MemoryManager.ts # Session builder and message token sanitization logic
│       ├── cron.ts          # Scheduler for background actions / database updates
│       └── prisma.ts        # Prisma Client global instantiation
├── .env.example             # Template for local environment configuration
└── package.json             # App dependencies & run scripts
```

---

## ⚙️ Getting Started

### 📋 Prerequisites

Ensure you have **Node.js (v18.x or later)** and **npm** installed on your local machine.

### 🔧 Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/Karthikn-code/NKortex-ai.git
    cd NKortex-ai
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Setup Environment Variables:**
    Copy the template file `.env.example` to create a local `.env.local` file:
    ```bash
    cp .env.example .env.local
    ```
    Open `.env.local` and add your API keys:
    ```env
    GEMINI_API_KEY=your_gemini_api_key_here
    JOB_API_KEY=your_adzuna_api_key_here
    JOB_APP_ID=your_adzuna_app_id_here
    ```
    *(Note: If no keys are specified, NKortex will fall back to Offline Mode automatically).*

4.  **Database Migration & Schema Sync:**
    Synchronize the Prisma models with your local SQLite database:
    ```bash
    npx prisma db push
    ```
    Generate the Prisma Client:
    ```bash
    npx prisma generate
    ```

5.  **Run the Development Server:**
    ```bash
    npm run dev
    ```

    Open [http://localhost:3000](http://localhost:3000) in your browser to inspect the application!

---

## 🧠 System & Agent Flow Architecture

NKortex AI operates via a dual-layer cognitive architecture when processing user messages:

```mermaid
graph TD
    User(["User Prompt"]) --> PostRoute["src/app/api/chat/route.ts"]
    PostRoute --> IntentParser["AgentController.parseUserIntent"]
    
    IntentParser -->|General Query| GeneralPrompt["Standard System Prompt"]
    IntentParser -->|Career/Job Query| CareerPrompt["Job Assistant System Prompt"]
    
    CareerPrompt --> Extractor["OfflineNLP.createSearchFilter"]
    Extractor --> LiveSearch{"Fetch Adzuna API"}
    
    LiveSearch -->|API Key Present & Success| Results["Adzuna Active Listings"]
    LiveSearch -->|No Keys / Failed Fetch| MockResults["Local High-Quality Mocks"]
    
    GeneralPrompt --> GeminiCall{"Gemini API Model Dispatcher"}
    Results --> GeminiCall
    MockResults --> GeminiCall
    
    GeminiCall -->|Attempt 1| Gem25["gemini-2.5-flash"]
    Gem25 -->|Fallback if needed| Gem15["gemini-1.5-flash-latest"]
    Gem25 -->|No Key/Offline| OfflineText["Offline System Diagnostics Message"]
    Gem15 -->|Success| StreamResponse["Character-based Stream Response"]
    OfflineText --> StreamResponse
    StreamResponse --> DB["MemoryManager: Save in SQLite Database"]
    DB --> UI["Chat Workspace UI Update"]
```


---

## 🎨 Design Theme & Styles

NKortex AI employs a highly premium dark mode aesthetics:
*   **Vibrant Accent Colors:** Neo-cyan (`#00d8ff`), Neo-purple (`#8b5cf6`), and glass panel boundaries.
*   **Micro-interactions:** Interactive sidebar options, animated focus boundaries, and responsive dropdown selections.
*   **Fluid Layouts:** Double-column workspace dynamically shifting based on viewport constraints and chat state.
