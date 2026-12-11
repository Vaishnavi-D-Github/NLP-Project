# Mindful — Mental Health Chatbot

## Project documentation and design reference

This document describes the project as implemented in `Chat/app.py`, its templates, the Ollama client, and MongoDB collections. Mermaid diagrams provide both a high-level design (HLD) and low-level design (LLD). A Mermaid-capable Markdown viewer can render the flowcharts. The LLD diagrams are also suitable as prompts or source material for generating rendered diagrams with ChatGPT.

## 1. Purpose and scope

Mindful is a Flask web application combining account registration and login, a dashboard, schedule management, routine task tracking, habit tracking, and a mental-wellness chatbot. The browser receives HTML rendered with Jinja for page requests. The chatbot endpoint returns JSON to the page's JavaScript.

The chatbot uses a local Ollama server with the `llama3.2` model for ordinary messages. A keyword matcher provides scripted responses for messages matching the `suicidal` category before the Ollama request. The other categories in `mental_responses.json` are detected but currently do not select scripted replies; ordinary messages continue to Ollama.

## 2. Technology and runtime

| Layer | Implementation |
|---|---|
| Web server and routing | Python, Flask (`Chat/app.py`) |
| Page rendering | Jinja2 templates in `Chat/Templates/` |
| Browser interface | HTML, CSS, and template JavaScript |
| Database | MongoDB at `mongodb://localhost:27017/`, database `Mental_Health_Assist` |
| Password storage | Flask-Bcrypt hashes |
| Chat inference | `Chat/llama_client.py` calls Ollama `http://localhost:11434/api/generate` |
| Crisis phrase configuration | `Chat/mental_responses.json` |
| Session | Flask signed cookie session; secret from `SECRET_KEY`, otherwise randomly generated at startup |

### Main files

```text
Mental_Health_Chatbot/
├── PROJECT_DOCUMENTATION.md
├── README.md
├── requirements.txt
└── Chat/
    ├── app.py
    ├── llama_client.py
    ├── mental_responses.json
    └── Templates/
        ├── Homepage.html
        ├── login.html
        ├── register.html
        ├── dashboard.html
        ├── index.html
        ├── scheduler_dashboard.html
        ├── add_schedule.html
        ├── routine_dashboard.html
        ├── add_task.html
        ├── habit_dashboard.html
        └── add_habit.html
```

The repository may also contain local virtual environment directories (`.venv`, `venv_new`, and `Chat/Lib`/`Chat/Scripts`). They are not application modules and should not be treated as source code.

## 3. High-level design (HLD)

### 3.1 Component flowchart

```mermaid
flowchart LR
    U[User] <--> B[Web browser<br/>HTML CSS JavaScript]
    B -->|HTTP page and form requests| F[Flask application<br/>Chat/app.py]
    F -->|Render page| T[Jinja templates<br/>Chat/Templates]
    T -->|HTML response| B
    F -->|Read/write documents| M[(MongoDB<br/>Mental_Health_Assist)]
    F -->|Load keyword patterns| R[mental_responses.json]
    F -->|Prompt| L[llama_client.py]
    L -->|HTTP POST /api/generate| O[Ollama server<br/>localhost:11434]
    O --> Q[LLaMA model<br/>llama3.2]
    Q -->|Generated text| O
    O -->|JSON response| L
    L -->|Reply text| F
    F -->|JSON chat reply| B
```

### 3.2 User journey flowchart

```mermaid
flowchart TD
    A[Open application /] --> H[Homepage]
    H -->|Register| R[Registration form]
    H -->|Login| L[Login form]
    R -->|New username| L
    R -->|Existing username| R
    L -->|Invalid credentials| L
    L -->|Valid credentials: set session, redirect| D[Dashboard]
    D --> S[Scheduler]
    D --> RT[Routine]
    D --> HB[Habits]
    D --> C[AI Companion]
    S --> D
    RT --> D
    HB --> D
    C --> D
    D -->|Logout: clear session| L
    S -. unauthenticated request .-> L
    RT -. unauthenticated request .-> L
    HB -. unauthenticated request .-> L
    C -. unauthenticated request .-> L
```

### 3.3 Responsibilities

- **Browser/templates:** collect form input, render pages, present chatbot messages, and submit feature updates.
- **Flask route layer:** validates the session for protected page/feature routes, coordinates MongoDB operations, renders templates, and chooses HTML redirects or JSON responses.
- **MongoDB:** stores accounts and feature data. Routine tasks and habits are associated with a user ID. Scheduler documents currently are not user-scoped.
- **Chat layer:** checks for configured patterns, returns a scripted crisis response for the `suicidal` tag, or builds an in-memory conversation prompt and calls Ollama.

## 4. Low-level design (LLD)

### 4.1 Authentication and redirection flow

```mermaid
flowchart TD
    A[GET /login] --> B[Render login.html]
    C[POST /login with username and password] --> D[Find account in Users collection]
    D --> E{Account exists and bcrypt hash matches?}
    E -->|No| F[Render login.html with Invalid Credentials]
    E -->|Yes| G[Set session user_id and username]
    G --> H[302 redirect to url_for dashboard]
    H --> I[GET /dashboard]
    I --> J{username in session?}
    J -->|Yes| K[Render dashboard.html]
    J -->|No| L[302 redirect to /login]
    M[GET /logout] --> N[Remove user_id and username from session]
    N --> O[Flash logged-out message]
    O --> P[302 redirect to /login]
```

On successful registration, the app inserts a bcrypt-hashed password and redirects to `/login`. If the username already exists, it renders `register.html` with an error on that response. This preserves the duplicate-name message rather than losing it in a redirect.

### 4.2 Authenticated feature request flow

```mermaid
flowchart TD
    A[Browser requests feature page or submits feature form] --> B[Flask route]
    B --> C{Required session value available?}
    C -->|No| D[302 redirect to /login]
    C -->|Yes| E{Request type}
    E -->|GET page| F[Read relevant MongoDB documents]
    F --> G[Render feature template]
    E -->|POST create/update/delete| H[Apply route operation in MongoDB]
    H --> I[302 redirect to feature dashboard]
    G --> J[Browser displays response]
    I --> K[Browser follows redirect with GET]
    K --> F
```

This is the Post/Redirect/Get pattern for successful feature form submissions. Login was corrected to use the same pattern: the login POST now redirects to `/dashboard`, where the browser loads the dashboard URL with GET.

### 4.3 Chat request flow

```mermaid
flowchart TD
    A[Chat page JavaScript] -->|POST /chat JSON message and optional session_id| B[chat route]
    B --> C[Read message and choose session key]
    C --> D[match_pattern lowercases text and scans patterns]
    D --> E{Matched tag is suicidal?}
    E -->|Yes| F[Return configured scripted response as JSON]
    E -->|No| G[Create or retrieve CONVERSATIONS entry]
    G --> H[Append user message]
    H --> I{First message in in-memory conversation?}
    I -->|Yes| J[Prefix system prompt]
    I -->|No| K[Use conversation messages]
    J --> L[Include last 10 stored messages and Assistant marker]
    K --> L
    L --> M[call_ollama]
    M --> N[POST /api/generate to local Ollama]
    N --> O{Request successful?}
    O -->|Yes| P[Extract response text]
    O -->|No / exception| Q[Use fallback apology text]
    P --> R[Append assistant reply to memory]
    Q --> R
    R --> S[Return JSON: reply, tag, source=llama]
    F --> T[Chat page displays reply]
    S --> T
```

The crisis branch returns the first response configured for the `suicidal` tag with `source: scripted`. It exits before appending the turn to conversation memory or making an Ollama call. The non-crisis path stores both user and assistant messages in the process-local `CONVERSATIONS` dictionary. The optional `session_id` in the request body is used as the conversation key; otherwise the Flask `user_id` is used, falling back to `anon`.

### 4.4 Route and endpoint map

`url_for()` endpoint names are the Python view function names shown below.

| Endpoint | HTTP method(s) | Session check | Behavior and normal destination |
|---|---|---|---|
| `home` (`/`) | GET | No | Render `Homepage.html` |
| `register` (`/register`) | GET, POST | No | Show registration form; create user and redirect to `login`; duplicate username renders error |
| `login` (`/login`) | GET, POST | No | Validate bcrypt password; set session and redirect to `dashboard`; invalid credentials render error |
| `dashboard` (`/dashboard`) | GET | `username` | Render dashboard or redirect to `login` |
| `logout` (`/logout`) | GET | No | Clear session, flash message, redirect to `login` |
| `scheduler_dashboard` (`/scheduler_dashboard`) | GET | `username` | Read all schedules and render scheduler page; otherwise login redirect |
| `add_schedule` (`/add_schedule`) | GET, POST | `username` | Render form; insert schedule then redirect to scheduler dashboard |
| `update_scheduler` (`/update_schedules/<schedule_id>`) | GET, POST | `username` | Set schedule status to `done`, then redirect to scheduler dashboard |
| `routine_dashboard` (`/routine`) | GET | `user_id` | Read current user's routine tasks and render routine page |
| `add_task` (`/add_task`) | GET, POST | `user_id` | Render form; insert task then redirect to routine page |
| `update_task` (`/update_task/<task_id>`) | POST | `user_id` | Update current user's completion flag; redirect to routine page |
| `delete_task` (`/delete_task/<task_id>`) | POST | `user_id` | Delete current user's task; redirect to routine page |
| `habit_dashboard` (`/habits`) | GET | `user_id` | Read current user's habits and render habits page |
| `add_habit` (`/add_habit`) | GET, POST | `user_id` | Render form; insert habit if name supplied; redirect to habits page |
| `update_habit` (`/update_habit/<habit_id>`) | POST | `user_id` | Update current user's temporary check flag; redirect to habits page |
| `delete_habit` (`/delete_habit/<habit_id>`) | POST | `user_id` | Delete current user's habit; redirect to habits page |
| `chatbot` (`/chatbot`) | GET, POST | `username` | Render chatbot UI or redirect to login |
| `chat` (`/chat`) | POST | **No explicit check** | Accept JSON and return chatbot reply JSON |

### 4.5 Database design

Database: `Mental_Health_Assist`.

```mermaid
erDiagram
    Users {
        ObjectId _id PK
        string username
        string password "bcrypt hash"
    }
    Scheduler {
        ObjectId _id PK
        string task
        string date
        string time
        string status
    }
    Habits {
        ObjectId _id PK
        ObjectId user_id
        string habit
        int streak
        boolean temp_checked
        string last_updated
    }
    routine_tasks {
        ObjectId _id PK
        ObjectId user_id
        string task
        string time
        boolean completed
        string last_updated
    }
    HabitLogs {
        ObjectId _id PK
        ObjectId habit_id
        string date
        boolean completed
    }
    Users ||--o{ Habits : owns
    Users ||--o{ routine_tasks : owns
```

| Collection | Actual use |
|---|---|
| `Users` | Username and bcrypt password hash. Login looks up by username. |
| `Scheduler` | Task/date/time/status. Current queries are global and documents do not include `user_id`. |
| `Habits` | User-scoped habit name, streak, temporary daily check, and last-updated date. |
| `routine_tasks` | User-scoped task name, time, completion flag, and last-updated date. |
| `HabitLogs` | Collection handle is initialized, but the current routes do not read or write it. |

The `reset_task_status()` and `finalize_habits()` helper functions exist in `app.py`, but no current route or scheduler invokes them automatically. They should not be described as active scheduled jobs.

### 4.6 Application modules

**`Chat/app.py`** initializes Flask, bcrypt, MongoDB collection handles, loads `mental_responses.json`, declares the system prompt and in-memory chat store, implements pattern matching, and contains all HTTP route/business logic.

**`Chat/llama_client.py`** posts a non-streaming request to Ollama `/api/generate`, defaults to model `llama3.2`, sets temperature `0.7` and `num_predict` `200`, and allows 120 seconds for the request. It raises HTTP errors to the caller; `chat()` catches errors and sends a fallback reply.

**`Chat/mental_responses.json`** supplies a list of string patterns and response options for greeting, sadness, suicidal, and goodbye tags. Matching is a lowercase substring scan, so it is simple keyword matching rather than semantic classification. Only the suicidal category currently returns a configured scripted response from `chat()`.

**`Chat/Templates/`** contains 11 Jinja pages: homepage, login, registration, dashboard, chatbot, feature dashboards, and add forms. The HTML forms/navigation use Flask endpoint names through `url_for()` in most page templates. The homepage includes direct links for its login, registration, and chatbot controls.

## 5. Setup and launch

### Prerequisites

- Python compatible with installed packages (requirements specify Flask 3.1+, Flask-Bcrypt 1.0.1+, PyMongo 4.15+, Requests 2.32+).
- MongoDB running at `localhost:27017`.
- Ollama running at `localhost:11434` and the `llama3.2` model downloaded for AI replies.

### Launch from repository root (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
ollama pull llama3.2
Set-Location Chat
python app.py
```

Open `http://127.0.0.1:5000/`. The working directory matters because `app.py` opens `mental_responses.json` using a relative path. Provide a stable `SECRET_KEY` environment variable outside local development so sessions survive application restarts. The default `app.run(debug=True)` is development-only.

## 6. Results and verification record

The redirect corrections in the current source are:

1. Valid `POST /login` sets `user_id` and `username` in the session, then responds with a redirect to `/dashboard`. The subsequent dashboard request checks the session and renders `dashboard.html`.
2. Duplicate `POST /register` renders the registration page with the duplicate-username error instead of redirecting and dropping the local error value.
3. Successful registration redirects to `/login`; feature form updates redirect to the corresponding feature dashboard; unauthenticated protected page requests redirect to `/login`.

The Python source was parsed successfully for syntax after these changes. No live browser, MongoDB, or Ollama run is recorded here, so route-level and end-to-end runtime outcomes are **not verified by this documentation update**. Do not interpret the historical test claims in earlier documentation as fresh test results.

## 7. Known implementation constraints

- Scheduler records are global because they lack an owner ID and dashboard reads all records.
- `/chat` does not itself check for an authenticated session, even though the chatbot page does.
- `CONVERSATIONS` is process-local memory; conversations disappear on restart and are not shared between multiple worker processes.
- The conversation store is keyed by a request-provided `session_id` when present; the route does not validate that this ID belongs to the current logged-in user.
- The randomly generated default Flask secret changes on each restart, invalidating existing signed sessions.
- `reset_task_status()` and `finalize_habits()` are not scheduled or invoked by the current routes.
- `HabitLogs` is initialized but unused by current route code.
- The scheduler completion endpoint accepts GET as well as POST. Mutating actions should generally use POST.
- The app has limited form validation and no visible CSRF protection. It also starts with Flask debug mode enabled.
- Keyword substring matching can miss crisis language and can match words in unintended contexts. It must not be treated as clinical assessment or as a substitute for emergency or professional care.

## 8. Guidance for generating design diagrams

To regenerate a design diagram from this reference, use the following prompts:

**HLD prompt:** “Create a high-level architecture flowchart for Mindful using the HLD component flowchart and user journey in `PROJECT_DOCUMENTATION.md`. Show the browser, Flask routes, Jinja templates, MongoDB, response JSON path, pattern configuration, Ollama client, and LLaMA model. Preserve the distinction between HTML page requests and the JSON chat endpoint.”

**LLD prompt:** “Create low-level flowcharts from `PROJECT_DOCUMENTATION.md` for (1) registration/login/session redirects, (2) authenticated feature CRUD with Post/Redirect/Get, and (3) chatbot crisis-pattern and Ollama branches. Label route methods, session checks, database operations, response types, and redirect destinations. Show that `/chat` currently has no explicit session check and that only the `suicidal` match bypasses Ollama.”

When updating this document, inspect the current route handlers, template forms, collection operations, and `llama_client.py` first. Treat implementation as the source of truth; mark unverified behavior clearly and do not invent runtime results.
