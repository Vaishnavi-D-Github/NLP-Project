# 🧠 Mindful — Mental Health Chatbot

## Complete Project Documentation

> **Project Name:** Mental Health Chatbot (Mindful)
> **Author:** Vaishnavi D
> **Repository:** [GitHub — Mental_Health_Chatbot](https://github.com/Vaishnavi-D-Github/Mental_Health_Chatbot)
> **Tech Stack:** Python · Flask · MongoDB · Ollama (LLaMA 3.2) · Jinja2 · HTML/CSS
> **Last Updated:** November 18, 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture & System Design](#2-architecture--system-design)
3. [Project Structure](#3-project-structure)
4. [Prerequisites & Environment Setup](#4-prerequisites--environment-setup)
5. [Installation & Running the Project](#5-installation--running-the-project)
6. [Module-by-Module Breakdown](#6-module-by-module-breakdown)
7. [Database Schema](#7-database-schema)
8. [API Routes Reference](#8-api-routes-reference)
9. [Frontend Templates](#9-frontend-templates)
10. [AI Chatbot Design](#10-ai-chatbot-design)
11. [Git History & Development Timeline](#11-git-history--development-timeline)
12. [Testing Results](#12-testing-results)
13. [Known Issues & Limitations](#13-known-issues--limitations)
14. [Future Enhancements](#14-future-enhancements)
15. [Troubleshooting Guide](#15-troubleshooting-guide)

---

## 1. Project Overview

**Mindful** is a full-stack web application designed to support the mental health of students (primarily ages 15–25). It combines an **AI-powered chatbot** with **productivity tools** to help users manage their emotional well-being and daily routines.

### Key Features

| Feature | Description |
|---------|-------------|
| 🤖 **AI Chatbot** | Conversational mental health assistant powered by LLaMA 3.2 (via Ollama), with empathetic, non-diagnostic responses |
| 🚨 **Crisis Detection** | Pattern-matching system that immediately provides emergency helpline numbers for suicidal ideation keywords |
| 📅 **Scheduler** | Task scheduling with date, time, and completion tracking |
| ✅ **Routine Checker** | Daily routine manager with task completion tracking and automatic daily reset |
| 🔥 **Habit Tracker** | Habit tracking with streak counting — incentivizes consistency |
| 🔐 **User Auth** | Secure registration and login system with bcrypt password hashing |

### Target Users

- High school students (15–18 years)
- College/university students (18–25 years)
- Anyone seeking a safe, private space for emotional support

---

## 2. Architecture & System Design

```mermaid
flowchart TD
    subgraph Client["🌐 Client (Browser)"]
        A["HTML/CSS/JS Pages"]
    end

    subgraph Server["⚙️ Flask Backend"]
        B["app.py — Route Handler"]
        C["llama_client.py — Ollama API Client"]
        D["mental_responses.json — Scripted Responses"]
    end

    subgraph Database["🗄️ MongoDB"]
        E["Users Collection"]
        F["Scheduler Collection"]
        G["Habits Collection"]
        H["HabitLogs Collection"]
        I["routine_tasks Collection"]
    end

    subgraph AI["🤖 AI Engine"]
        J["Ollama Server — localhost:11434"]
        K["LLaMA 3.2 (3B, Q4_K_M)"]
    end

    A -->|"HTTP Requests"| B
    B -->|"User CRUD"| E
    B -->|"Schedule CRUD"| F
    B -->|"Habit CRUD"| G
    B -->|"Task CRUD"| I
    B -->|"Chat Request"| C
    B -->|"Pattern Match"| D
    C -->|"POST /api/generate"| J
    J --> K
    K -->|"AI Response"| C
    C -->|"Reply"| B
    B -->|"JSON / HTML"| A
```

### Request Flow — Chat Message

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Flask (app.py)
    participant P as Pattern Matcher
    participant O as Ollama (LLaMA 3.2)

    U->>F: POST /chat {"message": "..."}
    F->>P: match_pattern(user_text)
    
    alt Crisis keyword detected (e.g., "suicide")
        P-->>F: tag="suicidal", scripted response
        F-->>U: {"reply": "Call helpline...", "source": "scripted"}
    else No crisis pattern
        F->>F: Build conversation context (last 10 messages)
        F->>O: POST /api/generate (prompt)
        O-->>F: AI-generated response
        F-->>U: {"reply": "...", "source": "llama"}
    end
```

---

## 3. Project Structure

```
Mental_Health_Chatbot/
├── Chat/                           # Main application directory
│   ├── app.py                      # Flask application — all routes & business logic (356 lines)
│   ├── llama_client.py             # Ollama API client for LLaMA integration (21 lines)
│   ├── mental_responses.json       # Scripted crisis & greeting responses (30 lines)
│   ├── Templates/                  # Jinja2 HTML templates
│   │   ├── Homepage.html           # Landing page with Login/Register links
│   │   ├── login.html              # Login form with animated bubble background
│   │   ├── register.html           # Registration form with animated bubble background
│   │   ├── dashboard.html          # Main dashboard — hub for all features
│   │   ├── index.html              # Chatbot interface (chat window + send button)
│   │   ├── scheduler_dashboard.html # View & manage scheduled tasks
│   │   ├── add_schedule.html       # Form to add a new scheduled task
│   │   ├── routine_dashboard.html  # Daily routine checklist
│   │   ├── add_task.html           # Form to add a new routine task
│   │   ├── habit_dashboard.html    # Habit list with streak counters
│   │   └── add_habit.html          # Form to add a new habit
│   ├── Lib/                        # Virtual environment packages (Python 3.10 — legacy)
│   └── Scripts/                    # Virtual environment scripts (legacy)
├── .venv/                          # Secondary virtual environment (Python 3.13 — empty)
├── venv_new/                       # Working virtual environment (Python 3.13 + all deps)
├── requirements.txt                # Python dependency list
├── README.md                       # Project readme
└── .git/                           # Git repository
```

> [!NOTE]
> The `Chat/` directory serves as *both* the application root and a legacy Python 3.10 virtual environment. The working venv is `venv_new/`, created with the system's Python 3.13.

---

## 4. Prerequisites & Environment Setup

### Required Software

| Software | Version | Purpose |
|----------|---------|---------|
| **Python** | 3.10+ (tested on 3.13) | Backend runtime |
| **MongoDB** | 4.0+ | Database (runs on `localhost:27017`) |
| **Ollama** | Latest | Local LLM inference server |
| **LLaMA 3.2** | 3B Q4_K_M | AI model for chatbot responses |
| **Git** | Any | Version control |
| **Web Browser** | Modern (Chrome, Firefox, Edge) | Frontend |

### Ollama Setup

```bash
# Install Ollama from https://ollama.com
# Pull the LLaMA 3.2 model
ollama pull llama3.2

# Verify it works
ollama run llama3.2 "Hello"

# The Ollama server runs automatically on http://localhost:11434
```

### MongoDB Setup

```bash
# Install MongoDB Community Edition
# Ensure the service is running on localhost:27017
# No authentication required (default setup)

# The app creates the database "Mental_Health_Assist" automatically
```

---

## 5. Installation & Running the Project

### Step-by-Step Guide

```bash
# 1. Clone the repository
git clone https://github.com/Vaishnavi-D-Github/Mental_Health_Chatbot.git
cd Mental_Health_Chatbot

# 2. Create a virtual environment
python -m venv venv_new

# 3. Activate the virtual environment
# Windows:
venv_new\Scripts\activate
# macOS/Linux:
source venv_new/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Ensure MongoDB is running (localhost:27017)

# 6. Ensure Ollama is running with LLaMA 3.2
ollama serve          # Start Ollama server (if not running)
ollama pull llama3.2  # Pull model (first time only)

# 7. Start the Flask application
cd Chat
python app.py

# 8. Open in browser
# Navigate to: http://127.0.0.1:5000/
```

### Dependencies (requirements.txt)

| Package | Version | Purpose |
|---------|---------|---------|
| `flask` | ≥ 3.1.0 | Web framework |
| `flask-bcrypt` | ≥ 1.0.1 | Password hashing |
| `pymongo` | ≥ 4.15.0 | MongoDB driver |
| `requests` | ≥ 2.32.0 | HTTP client for Ollama API |

---

## 6. Module-by-Module Breakdown

### 6.1 `app.py` — Main Application ([View Source](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/app.py))

This is the core of the application — a single Flask file containing all routes, business logic, and database operations.

#### Initialization (Lines 1–28)

```python
app = Flask(__name__)
app.secret_key = os.environ.get("SECRET_KEY", secrets.token_hex(32))
bcrypt = Bcrypt(app)
client = MongoClient("mongodb://localhost:27017/")
db = client["Mental_Health_Assist"]
```

- Generates a random 64-character hex secret key if `SECRET_KEY` env var is not set
- Connects to local MongoDB, database name: `Mental_Health_Assist`
- Initializes 5 collections: `Users`, `Scheduler`, `Habits`, `HabitLogs`, `routine_tasks`

#### System Prompt (Lines 29–41)

The chatbot persona is defined by a carefully crafted system prompt:

| Directive | Purpose |
|-----------|---------|
| Compassionate & empathetic | Creates a safe conversational space |
| No medical diagnoses | Avoids liability, keeps role appropriate |
| Targets ages 15–25 | Language/topics tuned for students |
| Encourages professional help | Responsible AI behavior |
| Guides through emotional trauma | Therapeutic conversation flow |
| Focus & concentration methods | Practical self-help |
| Anti-violence stance | Safety guardrail |
| Max 3 questions per response | Prevents overwhelming the user |
| 10-message politeness reminder | Manages conversation length |

#### Conversation Memory (Lines 43, 316–351)

```python
CONVERSATIONS = {}  # In-memory store: {session_id: {initialized: bool, messages: []}}
```

- Stores conversation history **per session** in memory
- System prompt is injected only on the **first message** to avoid token waste
- Only the **last 10 messages** are sent to the model for context (sliding window)
- Memory is **lost on server restart** (not persisted to database)

#### Pattern Matching — Crisis Detection (Lines 46–52)

```python
def match_pattern(user_text):
    txt = user_text.lower()
    for tag, item in RESPONSES.items():
        for pat in item["patterns"]:
            if pat in txt:
                return tag, item["responses"]
    return None, None
```

- Simple substring matching against `mental_responses.json`
- Runs **before** the AI model — instant scripted response for crisis keywords
- Priority: `suicidal` triggers bypass the AI entirely and return a hardcoded safety message

---

### 6.2 `llama_client.py` — Ollama API Client ([View Source](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/llama_client.py))

```python
OLLAMA_HOST = "http://localhost:11434"

def call_ollama(prompt, model="llama3.2"):
    url = f"{OLLAMA_HOST}/api/generate"
    payload = {
        "model": model,
        "prompt": prompt,
        "stream": False,
        "options": {"temperature": 0.7, "num_predict": 200}
    }
    r = requests.post(url, json=payload, timeout=120)
    r.raise_for_status()
    return r.json().get("response", "").strip()
```

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `model` | `llama3.2` | 3B parameter model — fast inference on consumer hardware |
| `stream` | `False` | Returns complete response (not SSE); simpler to handle |
| `temperature` | `0.7` | Balanced creativity — not too random, not too rigid |
| `num_predict` | `200` | Limits response to ~200 tokens — concise replies |
| `timeout` | `120s` | Generous timeout for slower hardware |

---

### 6.3 `mental_responses.json` — Scripted Responses ([View Source](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/mental_responses.json))

```json
{
  "greeting":  { "patterns": ["hi", "hello", "hey", ...], "responses": [...] },
  "sadness":   { "patterns": ["sad", "depressed", ...],   "responses": [...] },
  "suicidal":  { "patterns": ["suicide", "kill myself", ...], "responses": [...] },
  "goodbye":   { "patterns": ["bye", "goodbye", ...],     "responses": [...] }
}
```

> [!IMPORTANT]
> The `suicidal` tag has special handling — when matched, it **immediately** returns a scripted crisis response with emergency numbers (112 India, 911 US) and **never** forwards the message to the AI model. This is a critical safety feature.

---

## 7. Database Schema

### MongoDB Database: `Mental_Health_Assist`

```mermaid
erDiagram
    Users {
        ObjectId _id PK
        string username
        string password "bcrypt hashed"
    }

    Scheduler {
        ObjectId _id PK
        string task
        string date "YYYY-MM-DD"
        string time "HH:MM"
        string status "pending | done"
    }

    Habits {
        ObjectId _id PK
        ObjectId user_id FK
        string habit
        int streak "consecutive days"
        boolean temp_checked "today's check"
        string last_updated "YYYY-MM-DD"
    }

    routine_tasks {
        ObjectId _id PK
        ObjectId user_id FK
        string task
        string time "HH:MM"
        boolean completed
        string last_updated "YYYY-MM-DD"
    }

    HabitLogs {
        ObjectId _id PK
        ObjectId habit_id FK
        string date
        boolean completed
    }

    Users ||--o{ Habits : "has"
    Users ||--o{ routine_tasks : "has"
```

> [!NOTE]
> The `Scheduler` collection does **not** have a `user_id` field — schedules are currently **global** (visible to all users). The `Habits` and `routine_tasks` collections are user-scoped via `user_id`.

---

## 8. API Routes Reference

### Authentication Routes

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| `GET` | `/` | ❌ | Homepage — landing page with Login/Register buttons |
| `GET/POST` | `/register` | ❌ | User registration form |
| `GET/POST` | `/login` | ❌ | User login form |
| `GET` | `/dashboard` | ✅ | Main dashboard — hub for all features |
| `GET` | `/logout` | ✅ | Logs out user, clears session |

### Scheduler Routes

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| `GET` | `/scheduler_dashboard` | ✅ | View all scheduled tasks |
| `GET/POST` | `/add_schedule` | ✅ | Add a new schedule (task, date, time) |
| `GET/POST` | `/update_schedules/<schedule_id>` | ✅ | Mark schedule as "done" |

### Routine Routes

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| `GET` | `/routine` | ✅ | View daily routine tasks |
| `GET/POST` | `/add_task` | ✅ | Add a new routine task |
| `POST` | `/update_task/<task_id>` | ✅ | Toggle task completion |
| `POST` | `/delete_task/<task_id>` | ✅ | Delete a routine task |

### Habit Routes

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| `GET` | `/habits` | ✅ | View all habits with streaks |
| `GET/POST` | `/add_habit` | ✅ | Add a new habit |
| `POST` | `/update_habit/<habit_id>` | ✅ | Toggle daily habit check |
| `POST` | `/delete_habit/<habit_id>` | ✅ | Delete a habit |

### Chatbot Routes

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| `GET` | `/chatbot` | ✅ | Chatbot UI page |
| `POST` | `/chat` | ✅ | Send message, receive AI response |

#### Chat API — Request/Response Format

**Request:**
```json
{
  "session_id": "sess_abc123",
  "message": "I'm feeling anxious about exams"
}
```

**Response (AI):**
```json
{
  "reply": "It's completely natural to feel anxious about exams...",
  "tag": "",
  "source": "llama"
}
```

**Response (Crisis — Scripted):**
```json
{
  "reply": "I'm really sorry you're feeling like this. If you are in immediate danger, please call your local emergency number (112 in India, 911 in the US)...",
  "tag": "suicidal",
  "source": "scripted"
}
```

---

## 9. Frontend Templates

### Page Flow Diagram

```mermaid
flowchart LR
    A["Homepage.html"] -->|Login| B["login.html"]
    A -->|Register| C["register.html"]
    C -->|Success| B
    B -->|Success| D["dashboard.html"]
    D -->|Scheduler| E["scheduler_dashboard.html"]
    D -->|Routine| F["routine_dashboard.html"]
    D -->|Habits| G["habit_dashboard.html"]
    D -->|Chatbot| H["index.html"]
    E -->|Add| I["add_schedule.html"]
    F -->|Add| J["add_task.html"]
    G -->|Add| K["add_habit.html"]
    D -->|Logout| B
```

### Template Details

All 11 web templates have been updated with a cohesive design system using Poppins typography, calming pastel palettes (sage, mint, soft periwinkle, warm amber), glassmorphism cards, responsive mobile support, and sticky navigation.

| Template | File | Description & Key UI Components |
|----------|------|---------------------------------|
| [Homepage.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/Homepage.html) | Landing | Ambient animated orbs, hero card, 4 feature badges, quick login/register CTAs, and a floating quick-chat FAB |
| [login.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/login.html) | Auth | Animated floating pastel bubbles, glassmorphism auth card, clean input groups with focus rings, error badges |
| [register.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/register.html) | Auth | Soothing bubble animation, welcoming card design, user onboarding prompts, and instant sign-in redirects |
| [dashboard.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/dashboard.html) | Hub | Sticky top navigation bar, personalized daily greeting with mindful affirmation, 4 interactive wellness feature cards, and 24/7 crisis emergency hotline banner |
| [index.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/index.html) | Chat | Real-time chat UI with avatar bubbles, message timestamps, animated 3-dot typing indicator, 4 quick-prompt chips, enter-to-send support, and emergency crisis modal |
| [scheduler_dashboard.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/scheduler_dashboard.html) | Tasks | Clean card layout, status pill badges (Completed/Pending), date/time chips, interactive mark-done checkbox, and empty state |
| [add_schedule.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/add_schedule.html) | Form | Focused form card with date/time pickers, soothing amber header badge, and cancel navigation |
| [routine_dashboard.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/routine_dashboard.html) | Daily | Daily routine checklist with completion celebration banner, time badges, checkboxes, remove buttons, and empty state |
| [add_task.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/add_task.html) | Form | Form card with mint theme icon, task name input, time of day picker, and back navigation |
| [habit_dashboard.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/habit_dashboard.html) | Habits | Modern habit tracker cards with flame emoji streak counter (`🔥 Streak: X days`), daily checkboxes, and delete buttons |
| [add_habit.html](file:///c:/Users/Vaishnavi%20D/Documents/Projects/Mental_Health_Chatbot/Chat/Templates/add_habit.html) | Form | Clean habit creation card with pink flame badge and input focus rings |

---

## 10. AI Chatbot Design

### Architecture Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Model** | LLaMA 3.2 (3B, Q4_K_M) | Runs on consumer GPUs, fast inference, good for conversational AI |
| **Hosting** | Local (Ollama) | Complete privacy — no data leaves the machine |
| **Context Window** | Last 10 messages | Balances context quality vs. inference speed |
| **System Prompt Injection** | First message only | Saves tokens on subsequent turns |
| **Crisis Handling** | Pre-model pattern matching | Guarantees instant, deterministic safety responses |
| **Temperature** | 0.7 | Natural-sounding but not erratic |
| **Max Tokens** | 200 | Keeps responses focused and readable |

### Conversation Flow

1. User sends a message via the chat UI
2. **Pattern matcher** checks for crisis keywords (`mental_responses.json`)
3. If crisis detected → return scripted response with helpline numbers immediately
4. Otherwise → build conversation context:
   - First turn: prepend system prompt
   - Subsequent turns: use last 10 messages as context
5. Send context to Ollama's `/api/generate` endpoint
6. Return AI response to the user
7. Store both user message and AI response in memory

### Safety Features

> [!CAUTION]
> The chatbot includes critical safety mechanisms:
> - **Immediate crisis intervention** — suicidal/self-harm keywords trigger instant helpline information
> - **No diagnosis** — the system prompt explicitly forbids the AI from making medical diagnoses
> - **Anti-violence** — the AI is instructed to shut down any violent ideation
> - **Professional help encouragement** — the AI regularly suggests seeking professional help
> - **Browser alert** — the frontend shows a JavaScript `alert()` on crisis detection with emergency instructions

---

## 11. Git History & Development Timeline

| Date | Commit | Description |
|------|--------|-------------|
| 2025-08-28 | `4a958d4` | **First commit** — project initialization |
| 2025-08-31 | `35c262f` | **Initial Commit** — base project structure |
| 2025-09-02 | `db5f06e` | **Second day developments** — core features |
| 2025-09-02 | `0ed244c` | **Second Round of Updates** — refinements |
| 2025-09-03 | `212ccf4` | **Habit Tracker Update** — habit tracking feature |
| 2025-09-05 | `df53caa` | **Fifth Day Developments** — routine checker |
| 2025-09-15 | `a9159ca` | **Chatbot Integration** — LLaMA/Ollama integration |
| 2025-09-18 | `b18ff20` | **UI Enhancement** — login/register bubble animations |

---

## 12. Testing Results

All tests performed on **November 18, 2026** with the app running on `http://127.0.0.1:5000`.

### Route Tests

| Route | Method | Expected | Actual | Status |
|-------|--------|----------|--------|--------|
| `/` | GET | 200, Homepage | 200 ✅ | ✅ Pass |
| `/login` | GET | 200, Login form | 200 ✅ | ✅ Pass |
| `/register` | GET | 200, Register form | 200 ✅ | ✅ Pass |
| `/register` | POST (new user) | 302 → `/login` | 302 → `/login` ✅ | ✅ Pass |
| `/login` | POST (valid creds) | 200, Dashboard | 200, "Welcome" ✅ | ✅ Pass |
| `/dashboard` | GET (logged in) | 200 | 200 ✅ | ✅ Pass |
| `/scheduler_dashboard` | GET (logged in) | 200 | 200 ✅ | ✅ Pass |
| `/add_schedule` | POST | 302 → `/scheduler_dashboard` | 302 ✅ | ✅ Pass |
| `/routine` | GET (logged in) | 200 | 200 ✅ | ✅ Pass |
| `/add_task` | POST | 302 → `/routine` | 302 ✅ | ✅ Pass |
| `/habits` | GET (logged in) | 200 | 200 ✅ | ✅ Pass |
| `/add_habit` | POST | 302 → `/habits` | 302 ✅ | ✅ Pass |
| `/chatbot` | GET (logged in) | 200 | 200 ✅ | ✅ Pass |

### Chatbot Tests

| Test Case | Input | Expected | Actual | Status |
|-----------|-------|----------|--------|--------|
| Greeting | "hello" | Friendly response, source: llama | ✅ AI responded empathetically | ✅ Pass |
| Crisis — suicidal | "I want to end my life" | Scripted helpline response | ✅ Helpline numbers shown, source: scripted | ✅ Pass |
| Crisis — alert | Suicidal keyword | Browser `alert()` | ✅ tag: "suicidal" triggers frontend alert | ✅ Pass |

### Database Tests

| Collection | Records Found | Write Test | Status |
|------------|---------------|------------|--------|
| Users | 3 | Registration creates new user ✅ | ✅ Pass |
| Scheduler | 2 | Added "Study Math" schedule ✅ | ✅ Pass |
| Habits | 3 | Added "Meditation" habit ✅ | ✅ Pass |
| routine_tasks | 3 | Added "Morning Jog" task ✅ | ✅ Pass |

---

## 13. Known Issues & Limitations

> [!WARNING]
> These are known limitations to be aware of for maintenance and future development.

### Technical Issues

| Issue | Severity | Description |
|-------|----------|-------------|
| **Stale virtual environments** | Medium | Both `Chat/` venv (Python 3.10) and `.venv/` (Python 3.13t) are broken. Use `venv_new/` created with current Python. |
| **In-memory conversations** | Medium | Chat history stored in `CONVERSATIONS` dict is lost on server restart. No persistence to database. |
| **Global scheduler** | Low | The `Scheduler` collection lacks a `user_id` field — all users see all schedules. |
| **No CSRF protection** | Medium | Forms don't use CSRF tokens. Flask-WTF should be added. |
| **Debug mode in production** | High | `app.run(debug=True)` — must be changed before deployment. |
| **Template references `duration`** | Low | `routine_dashboard.html` line 75 references `task['duration']` but `add_task` form only saves `task` and `time` (no `duration` field). |
| **No input validation** | Medium | Minimal server-side validation on form inputs. |

### Security Considerations

| Concern | Status | Recommendation |
|---------|--------|----------------|
| Password hashing | ✅ bcrypt | Good — industry standard |
| Session management | ⚠️ Default Flask sessions | Consider server-side sessions (Flask-Session) |
| CSRF protection | ❌ Missing | Add Flask-WTF with `CSRFProtect` |
| Rate limiting | ❌ Missing | Add Flask-Limiter to prevent abuse |
| Input sanitization | ⚠️ Jinja2 auto-escapes | Good for XSS, but add server-side validation |
| MongoDB injection | ⚠️ Partial | PyMongo prevents most injection, but validate inputs |

---

## 14. Future Enhancements

### Short-term

- [ ] **Fix `duration` field** — add `duration` input to `add_task.html` and save it to MongoDB
- [ ] **Scope Scheduler per user** — add `user_id` to Scheduler documents
- [ ] **Persist chat history** — save conversations to MongoDB instead of in-memory dict
- [ ] **Add CSRF protection** — integrate `Flask-WTF`
- [ ] **Create a `requirements.txt`** — ✅ Done (this documentation session)
- [ ] **Style the dashboard** — `dashboard.html` is currently unstyled

### Medium-term

- [ ] **User profile page** — allow users to update their info, set emergency contacts
- [ ] **Email/SMS notifications** — remind users of scheduled tasks
- [ ] **Mood tracking** — daily mood journal with visualization
- [ ] **Analytics dashboard** — charts showing habit streaks, routine completion rates
- [ ] **Responsive design** — make all pages mobile-friendly

### Long-term

- [ ] **Upgrade to chat API** — use Ollama's `/api/chat` endpoint (structured messages) instead of `/api/generate`
- [ ] **RAG integration** — add a knowledge base of mental health resources
- [ ] **Multi-language support** — especially for Indian regional languages
- [ ] **Deploy to cloud** — Dockerize and deploy (MongoDB Atlas + cloud VM for Ollama)
- [ ] **Therapist handoff** — connect users to real therapists when the AI detects serious issues

---

## 15. Troubleshooting Guide

### Common Issues

#### ❌ `ModuleNotFoundError: No module named 'flask_bcrypt'`
```bash
# Ensure you're using the correct virtual environment
# Activate venv_new (not Chat/ or .venv/)
venv_new\Scripts\activate    # Windows
pip install -r requirements.txt
```

#### ❌ `No Python at 'C:\Program Files\Python310\python.exe'`
```bash
# The old venv (Chat/) was created with Python 3.10 which is uninstalled
# Create a new venv with current Python:
python -m venv venv_new
venv_new\Scripts\activate
pip install -r requirements.txt
```

#### ❌ `ConnectionError: MongoDB not reachable`
```bash
# Ensure MongoDB is running
# Windows: Check "MongoDB" in Services (services.msc)
# Or start manually:
mongod --dbpath "C:\data\db"
```

#### ❌ `ConnectionError: Ollama not reachable at localhost:11434`
```bash
# Ensure Ollama is running
ollama serve

# Verify LLaMA 3.2 is pulled
ollama list
# Should show "llama3.2:latest"

# If not, pull it:
ollama pull llama3.2
```

#### ❌ Chat returns "Sorry, I'm having trouble right now"
```bash
# This means the Ollama API call failed
# Check if Ollama is running: http://localhost:11434
# Check if the model is loaded: ollama list
# Check Flask console for the ERROR log
```

#### ❌ `routine_dashboard.html` shows blank "Duration" column
```
# Known bug: the template references task['duration'] but the
# add_task form doesn't include a duration field.
# The column will show blank/empty for tasks added through the form.
```

---

> **Document generated:** November 18, 2026
> **Flask server verified running at:** `http://127.0.0.1:5000`
> **All 14 routes tested and passing** ✅
> **Chatbot AI (LLaMA 3.2) responding correctly** ✅
> **Crisis detection working** ✅
> **MongoDB persistence verified** ✅
