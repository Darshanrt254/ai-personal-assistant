# 🤖 Personal AI Assistant (`n8n` + `Google Gemini` + `Streamlit`)

An agentic **AI Personal Assistant** built with a **Streamlit** conversational web interface and an **n8n AI Agent** backend powered by **Google Gemini**. Instead of relying on hardcoded command rules, the assistant interprets natural-language requests, maintains short-term conversational context, and dynamically selects and chains real-world productivity tools.

> 📌 **Project Showcase:** [LinkedIn Post & Demo](https://lnkd.in/p/deXMYmKa)

---

## ✨ Capabilities

| Domain | Actions Supported | Backend Integration |
| :--- | :--- | :--- |
| 📅 **Google Calendar** | Create, fetch, update, and delete events | Google Calendar API (`Create_event`, `Get_event`, `Update_event`, `Delete_event`) |
| 📧 **Gmail** | Read, search, and send emails | Gmail API (`Send a Gmail`, `Get a Gmail`, `Get many Emails`) |
| 📝 **Google Tasks** | Create, view, list, and delete tasks | Google Tasks API (`Create a Google Task`, `Get a Task`, `Get many tasks`, `Delete task`) |
| 💰 **Expense Tracking** | Log new expenses, retrieve entries, and compute totals | Google Sheets (`Add Expense`, `Get Expenses`) + `Calculator` tool |
| 🌐 **Web Search** | Search the web for live information and summarize results | SearchAPI (`Search google in SearchApi`) |
| 🧠 **Conversational Memory** | Maintain context across follow-up turns in a session | n8n `Simple Memory` + Streamlit session state |

---

## ⚙️ How It Works

1. **User Prompt** — The user enters a natural-language request in the Streamlit chat interface ([`app.py`](app.py)).
2. **Webhook Trigger** — Streamlit sends a `POST` request (`{"message": "..."}`) to the n8n **Webhook** endpoint.
3. **Intent & Tool Selection** — The n8n **AI Agent** node (powered by **Google Gemini Chat Model** with **Simple Memory**) determines the user's intent and dynamically chooses which tool—or combination of tools—to invoke.
4. **Tool Execution** — Depending on the request, the agent interacts with Google Calendar, Gmail, Google Tasks, Google Sheets, the Calculator, or SearchAPI.
5. **Natural-Language Response** — The **Respond to Webhook** node returns the synthesized answer (`[{"output": "..."}]`) to Streamlit, which renders it cleanly in the chat feed.

```mermaid
flowchart LR
    U[User in Streamlit UI] -->|POST /webhook| W[n8n Webhook]
    W --> A[n8n AI Agent]
    G[Google Gemini Chat Model] --> A
    M[Simple Memory] --> A
    A --> S[SearchAPI Web Search]
    A --> C[Google Calendar]
    A --> GM[Gmail]
    A --> EX[Google Sheets + Calculator]
    A --> T[Google Tasks]
    A --> R[Respond to Webhook]
    R -->|JSON output| U
```

---

## 🖼️ Website & Workflow Walkthrough

### 1. n8n AI Agent Architecture

![n8n Personal Assistant Workflow](assets/n8n-workflow.jpg)

The backend is orchestrated in **n8n** as a single unified agent workflow:
- **Entry & Exit:** A `POST` **Webhook** feeds incoming user prompts into the **AI Agent** node, and **Respond to Webhook** returns the final formatted output to the web app.
- **Brain & Context:** **Google Gemini Chat Model** handles reasoning and tool calling, paired with **Simple Memory** for conversational continuity.
- **Modular Tool Groups:**
  - **Google Search:** `Search google in SearchApi` for real-time web lookups.
  - **Calendar:** `Create_event`, `Get_event`, `Update_event`, `Delete_event`.
  - **Gmail Tools:** `Send a Gmail`, `Get a Gmail`, `Get many Emails`.
  - **Expense Tracking:** `Add Expense` (append row), `Get Expenses` (read sheet), and `Calculator` for accurate totals.
  - **Task Tools:** `Create a Google Task`, `Get a Task`, `Get many tasks`, `Delete task`.

---

### 2. Web Interface: Multi-Tool Chaining & Expense Tracking

![Streamlit UI — Calendar, Email, and Expense Tracking](assets/ui-calendar-expenses.jpg)

The **Streamlit** frontend ([`app.py`](app.py)) provides a clean dark-mode chat experience (`#0f172a` canvas, `#111827` sidebar, `#38bdf8` accent header):
- **Left Sidebar (`🤖 AI Assistant`):** Displays the quick-reference **Capabilities** list (*Answer Questions*, *Manage Calendar*, *Read & Send Emails*, *Notes & Tasks*, *Expense Tracking*, *AI Automation*) and a **🗑 Clear Chat** button to reset the conversation (`st.session_state.messages`).
- **Multi-Tool Orchestration Example:**
  - **Prompt:** *"Make an event : Meet with Darshan at 8pm send a reminder about it to Darshan (darshan.naik.rt25406@gmail.com)"*
  - **Result:** The agent automatically chains **Google Calendar** (`Create_event`) and **Gmail** (`Send a Gmail`) in one turn and confirms both actions in plain English.
- **Expense Tracking & Calculation Example:**
  - **Prompt:** *"can you list all my expenses and give me total expenses"*
  - **Result:** The agent reads logged rows from **Google Sheets** (`Lunch: 100rs`, `Travel: 342rs`, `Gifts: 1025rs`, `Dinner: 654rs`), uses the **Calculator** tool, and reports `Total Expenses: 2121rs`.

---

### 3. Live Web Search & Summarization

![Streamlit UI — Web Search and Summarization](assets/ui-web-search.jpg)

- **Prompt:** *"go to the web and search for Siya and Ketan case updates"*
- **Result:** Instead of dumping raw search JSON, the agent queries **SearchAPI**, synthesizes key developments across media reports, and formats a structured markdown breakdown with bulleted highlights directly inside the chat stream.

---

## 🛠️ Tech Stack

- **Frontend:** [Streamlit](https://streamlit.io/), Python, `requests`, custom CSS
- **Workflow & Agent Orchestration:** [n8n](https://n8n.io/) (`Webhook`, `AI Agent`, `Simple Memory`, `Respond to Webhook`)
- **LLM:** Google Gemini (`Google Gemini Chat Model`)
- **Tool Integrations:** Google Calendar API, Gmail API, Google Tasks API, Google Sheets, Calculator, SearchAPI

---

## 🚀 Getting Started

### Prerequisites

- Python `3.9+`
- An active **n8n** workflow configured with:
  - A `POST` Webhook trigger returning `[{"output": "<response>"}]`
  - Google Gemini API credentials
  - OAuth/API credentials for Google Calendar, Gmail, Google Tasks, Google Sheets, and SearchAPI

### Installation & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/Darshanrt254/ai-personal-assistant.git
   cd ai-personal-assistant
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure the n8n Webhook URL (optional)**

   By default, [`app.py`](app.py) uses the configured `N8N_WEBHOOK_URL` fallback. To point it at your own n8n instance, set the `N8N_WEBHOOK_URL` environment variable:
   ```bash
   # Linux / macOS
   export N8N_WEBHOOK_URL="https://your-n8n-instance.app.n8n.cloud/webhook/your-webhook-id"

   # Windows (PowerShell)
   $env:N8N_WEBHOOK_URL="https://your-n8n-instance.app.n8n.cloud/webhook/your-webhook-id"
   ```

4. **Launch the Streamlit app**
   ```bash
   streamlit run app.py
   ```

---

## 📁 Project Structure

```text
ai-personal-assistant/
├── app.py                          # Streamlit chat UI & n8n webhook client
├── requirements.txt                # Python dependencies (streamlit, requests)
├── .gitignore                      # Standard Python, env, and IDE ignores
├── assets/
│   ├── n8n-workflow.jpg            # n8n AI Agent workflow canvas screenshot
│   ├── ui-calendar-expenses.jpg    # Multi-tool calendar/email & expense demo
│   └── ui-web-search.jpg           # Live web search & summarization demo
└── README.md                       # Project documentation & visual walkthrough
```

---

## 💡 Challenges & Key Learnings

- **Reliable Tool Selection:** Ensuring the AI agent consistently picks the right tool (or sequence of tools) when user requests vary in phrasing.
- **Prompt Engineering:** Crafting system instructions so the agent handles multi-step requests (e.g., creating a calendar event *and* emailing a reminder) and transforms raw API outputs into clean, human-friendly responses.
- **Agent Design:** Building effective AI agents goes beyond wiring APIs—it requires well-scoped tools, clear tool descriptions, and reliable workflow orchestration.

---

## 🔮 What's Next (Roadmap)

- [ ] Persistent **long-term memory** across sessions
- [ ] **RAG** over personal documents and notes
- [ ] **Voice interaction** (speech-to-text & text-to-speech)
- [ ] **WhatsApp / Telegram** messaging integrations
- [ ] Additional productivity tools and scheduled automations

---

## 👤 Author

**Darshan Naik**
- GitHub: [@Darshanrt254](https://github.com/Darshanrt254)
- LinkedIn: [darshannaik344](https://linkedin.com/in/darshannaik344) | [Project Post](https://lnkd.in/p/deXMYmKa)
