# Python Crash Course for AI (by Codebasics)

A hands-on Python crash course designed to take you from Python fundamentals to building real AI-powered applications with **Google Gemini**, **Streamlit**, **FastAPI**, and **SQLite**.

---

## Course Structure

| # | Topic | Files | What You'll Learn |
|---|---|---|---|
| 1 | Data Types & Loops | [`1_datatypes_functions/datatypes_and_for_loop.ipynb`](1_datatypes_functions/datatypes_and_for_loop.ipynb) | Variables, basic data types, lists, dictionaries, tuples, `if` conditions, and `for` loops |
| 2 | Functions | [`2_functions/functions.ipynb`](2_functions/functions.ipynb) | Defining functions, type hints, `*args` / `**kwargs`, and the Chai Bill Calculator exercise |
| 3 | Classes & Data Models | [`3_classes_overview/classes.ipynb`](3_classes_overview/classes.ipynb) | Objects, methods, classes, and Pydantic `BaseModel` |
| 4 | Calling an LLM | [`4_call_llm/simple_llm_call.ipynb`](4_call_llm/simple_llm_call.ipynb), [`4_call_llm/app.py`](4_call_llm/app.py) | Calling Google Gemini (`google-genai`) and building a Streamlit Recipe Generator app |
| 5 | Error Handling | [`5_error_handling/error_handling.ipynb`](5_error_handling/error_handling.ipynb) | Reading tracebacks, common Python error types, and handling failures with `try` / `except` |
| 6 | Chatbot with Memory | [`6_chatbot_memory/chatbot.ipynb`](6_chatbot_memory/chatbot.ipynb), [`6_chatbot_memory/app.py`](6_chatbot_memory/app.py) | Maintaining conversation history in a list and building a stateful Streamlit chat app |
| 7 | Structured Output | [`7_structured_output/structured_output.ipynb`](7_structured_output/structured_output.ipynb) | Getting reliable JSON outputs from Gemini using Pydantic schemas |
| 8 | Reading & Writing Files | [`8_files/files.ipynb`](8_files/files.ipynb), [`8_files/meeting.txt`](8_files/meeting.txt) | File I/O with `with open(...)` and feeding document text to an LLM |
| 9 | Calling External APIs | [`9_calling_apis/calling_apis.ipynb`](9_calling_apis/calling_apis.ipynb) | Making HTTP requests with `requests`, query parameters, error handling, and giving an LLM live data |
| 10 | Build Your Own AI API | [`10_fastapi/README.md`](10_fastapi/README.md), [`10_fastapi/main.py`](10_fastapi/main.py) | Setting up projects with `uv` and building REST endpoints (`GET`/`POST`) with FastAPI + Gemini |
| 11 | Databases (SQLite) | [`11_databases/sqlite_basics.ipynb`](11_databases/sqlite_basics.ipynb) | Creating tables, inserting records, and querying data using Python's built-in `sqlite3` |
| 12 | Capstone: Customer Feedback Analyzer | [`12_project_feedback_analyzer/README.md`](12_project_feedback_analyzer/README.md) | End-to-end app combining a FastAPI + Gemini backend ([`api.py`](12_project_feedback_analyzer/api.py)), Streamlit dashboard ([`app.py`](12_project_feedback_analyzer/app.py)), and SQLite persistence ([`database.py`](12_project_feedback_analyzer/database.py)) |

---

## Prerequisites & Setup

### 1. API Key Configuration

Lessons 4–12 use the Google Gemini API via the `google-genai` SDK.

1. Copy [`sample.env`](sample.env) to `.env` in the repository root (and inside `10_fastapi/` or `12_project_feedback_analyzer/` when running those standalone `uv` projects):
   ```env
   GOOGLE_API_KEY=<your google api key>
   ```
2. `.env` is ignored by Git (see [`.gitignore`](.gitignore)) so your key stays private.

### 2. Running the Notebooks (Lessons 1–9 & 11)

Install the packages used across the notebooks in your Python environment:

```bash
pip install google-genai python-dotenv pydantic requests streamlit jupyter
```

Then launch Jupyter to open the `.ipynb` files:

```bash
jupyter notebook
```

### 3. Running the Streamlit Apps (Lessons 4 & 6)

- **Recipe Generator (Lesson 4):**
  ```bash
  streamlit run 4_call_llm/app.py
  ```
- **Chatbot with Memory (Lesson 6):**
  ```bash
  streamlit run 6_chatbot_memory/app.py
  ```

### 4. Running the `uv` + FastAPI Projects (Lessons 10 & 12)

Lessons 10 and 12 are self-contained projects managed with [`uv`](https://docs.astral.sh/uv/) (`pyproject.toml` + `uv.lock`).

- **Lesson 10 — FastAPI Sentiment Service:**
  ```bash
  cd 10_fastapi
  uv sync
  uv run fastapi dev main.py
  ```
  See [`10_fastapi/README.md`](10_fastapi/README.md) for the full walkthrough and interactive `/docs` instructions.

- **Lesson 12 — Customer Feedback Analyzer (2 terminals):**
  ```bash
  # Terminal 1: Backend API
  cd 12_project_feedback_analyzer
  uv sync
  uv run fastapi dev api.py

  # Terminal 2: Streamlit Frontend
  cd 12_project_feedback_analyzer
  uv run streamlit run app.py
  ```
  See [`12_project_feedback_analyzer/README.md`](12_project_feedback_analyzer/README.md) for full details and sample inputs ([`sample_reviews.txt`](12_project_feedback_analyzer/sample_reviews.txt)).
