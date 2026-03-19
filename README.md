# 🖊️ Blog Writing Agent

An AI-powered, multi-agent blog writing system built with **LangGraph**, **LangChain**, and **Streamlit**. Given a topic, it autonomously plans, researches, writes, and illustrates a complete technical blog post — end to end.

---

## 🚀 Demo

> Enter any topic → Agent researches the web → Plans sections → Writes in parallel → Generates AI images → Exports polished Markdown

---

## ✨ Features

- 🔍 **Smart Research Routing** — Automatically decides if web research is needed (closed-book / hybrid / open-book modes)
- 🌐 **Live Web Research** — Fetches and synthesizes up-to-date sources using Tavily Search API
- 🧠 **Intelligent Planning** — Orchestrator LLM generates a structured multi-section blog plan with word targets, tags, and citation flags
- ⚡ **Parallel Section Writing** — Workers write each blog section simultaneously using LangGraph's fan-out pattern
- 🖼️ **AI Image Generation** — Automatically decides where diagrams help and generates them using Gemini's image model
- 📥 **Export Options** — Download as Markdown or a bundled ZIP (blog + images)
- 🗂️ **Past Blogs Library** — Browse and reload previously generated blogs from the sidebar
- 📊 **Live Progress Tracking** — Real-time node execution logs and state summary during generation

---

## 🏗️ Architecture

```
Topic Input
     │
     ▼
┌─────────┐
│ Router  │  ← Decides: closed_book / hybrid / open_book
└────┬────┘
     │
     ├── needs_research=True ──► ┌──────────┐
     │                           │ Research │  ← Tavily web search + evidence extraction
     │                           └────┬─────┘
     │                                │
     └────────────────────────────────▼
                               ┌──────────────┐
                               │ Orchestrator │  ← Generates structured blog plan (5–9 sections)
                               └──────┬───────┘
                                      │ Fan-out
                          ┌───────────┼───────────┐
                          ▼           ▼           ▼
                      ┌────────┐ ┌────────┐ ┌────────┐
                      │Worker 1│ │Worker 2│ │Worker N│  ← Parallel section writers
                      └────────┘ └────────┘ └────────┘
                                      │ Reduce
                               ┌──────▼───────┐
                               │ Merge Content│
                               └──────┬───────┘
                                      │
                               ┌──────▼───────┐
                               │ Decide Images│  ← Plans diagram placements
                               └──────┬───────┘
                                      │
                               ┌──────▼──────────────┐
                               │Generate & Place Images│  ← Gemini image generation
                               └──────┬──────────────┘
                                      │
                               ┌──────▼──────┐
                               │  Final Blog │
                               └─────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Agent Framework | LangGraph |
| LLM Orchestration | LangChain |
| Language Model | Qwen3-Coder (HuggingFace) |
| Image Generation | Gemini 2.5 Flash Image |
| Web Research | Tavily Search API |
| Output Parsing | Pydantic + PydanticOutputParser |
| Frontend | Streamlit |
| Data Validation | Pydantic v2 |

---

## 📁 Project Structure

```
blog-writing-agent/
├── bwa_backend.py       # LangGraph agent — all nodes, graph, schemas
├── bwa_frontend.py      # Streamlit UI
├── images/              # AI-generated images (auto-created)
├── *.md                 # Generated blog files (auto-saved)
├── .env                 # API keys (not committed)
├── requirements.txt     # Dependencies
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/blog-writing-agent.git
cd blog-writing-agent
```

### 2. Create and activate virtual environment

```bash
python3 -m venv myenv
source myenv/bin/activate      # Mac/Linux
myenv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up environment variables

Create a `.env` file in the root directory:

```env
HF_TOKEN=your_huggingface_token
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key      # optional, enables web research
LANGCHAIN_API_KEY=your_langsmith_key    # optional, enables tracing
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=blog-writing-agent
```

### 5. Run the app

```bash
streamlit run bwa_frontend.py
```

---

## 🔑 API Keys

| Key | Required | Purpose | Get it here |
|---|---|---|---|
| `HF_TOKEN` | ✅ Yes | Qwen LLM via HuggingFace | [huggingface.co](https://huggingface.co/settings/tokens) |
| `GOOGLE_API_KEY` | ✅ Yes | Gemini image generation | [aistudio.google.com](https://aistudio.google.com) |
| `TAVILY_API_KEY` | ⚠️ Optional | Live web research | [tavily.com](https://tavily.com) |
| `LANGCHAIN_API_KEY` | ⚠️ Optional | LangSmith tracing | [smith.langchain.com](https://smith.langchain.com) |

> Without `TAVILY_API_KEY`, the agent runs in closed-book mode (no web research).

---

## 🧠 How It Works

### 1. Router Node
Analyzes the topic and decides the research mode:
- **closed_book** — evergreen concepts (no research needed)
- **hybrid** — mix of evergreen + recent examples
- **open_book** — volatile/news topics (last 7 days)

### 2. Research Node
Runs multiple Tavily search queries, extracts and deduplicates evidence items with URLs, titles, and snippets.

### 3. Orchestrator Node
Plans 5–9 blog sections, each with a goal, bullet points, word target, and flags for `requires_research`, `requires_citations`, `requires_code`.

### 4. Worker Nodes (Parallel)
Each section is written simultaneously by a worker LLM, grounded in evidence and constrained to its bullet points and word target.

### 5. Reducer Subgraph
Merges all sections in order → decides image placements → generates AI diagrams using Gemini → produces final Markdown.

---

## 📸 UI Overview

| Tab | Description |
|---|---|
| 🧩 Plan | Structured table of all planned sections with metadata |
| 🔎 Evidence | Sources fetched during research with URLs and dates |
| 📝 Markdown Preview | Rendered blog with inline images |
| 🖼️ Images | AI-generated diagrams with download option |
| 🧾 Logs | Real-time node execution event log |

---

## 📦 Output

- **Markdown file** — auto-saved as `<blog_title>.md` in the project root
- **Images folder** — AI-generated diagrams saved in `images/`
- **Download options** — Raw `.md` or full bundle `.zip` from the UI

---

## 🔄 Supported Blog Types

| Type | Description |
|---|---|
| `explainer` | Concept explanations for developers |
| `tutorial` | Step-by-step how-to guides |
| `news_roundup` | Weekly AI/tech news summaries |
| `comparison` | Tool/framework comparisons |
| `system_design` | Architecture and design pattern breakdowns |

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

MIT License — feel free to use, modify, and distribute.

---

## 👩‍💻 Author

Built with ❤️ using LangGraph, LangChain, and Streamlit.
