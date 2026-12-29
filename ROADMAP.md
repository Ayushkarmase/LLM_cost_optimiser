# 10-Week Learning Roadmap: Hinglish LLM Cost Optimiser

**Goal:** Build a smart LLM router from scratch that sends easy Hindi-English (Hinglish) questions to a fast/cheap model and hard ones to a strong model, then measures **money saved vs. quality lost**.  
**Pace:** ~1–2 hours/day, 5 days/week (50 days total).  
**Cost:** ₹0 (100% free & local using Ollama + open-source Python tools).

---

## Week 1: Environment Setup & Python Foundations
- **Day 1:** Check/install Python, Git, and Ollama; create GitHub repo & `.gitignore`; first commit.
- **Day 2:** Python virtual environments (`venv`), `pip`, and running your first script.
- **Day 3:** Variables, dictionaries, and lists — representing LLM models and prices in Python.
- **Day 4:** Functions and basic token/cost math (calculating cost in ₹ per 1,000 tokens).
- **Day 5:** Reading and writing JSON files — saving a small Hinglish question dataset.

## Week 2: Local LLMs with Ollama & Hinglish Basics
- **Day 6:** Pull a small local model in Ollama (e.g., `llama3.2:1b` or `qwen2.5:1.5b`) and test it in terminal.
- **Day 7:** Pull a stronger local model (e.g., `qwen2.5:7b` or `llama3.1:8b`) and compare speed vs. quality.
- **Day 8:** Call Ollama from Python using `requests` (HTTP POST to `localhost:11434`).
- **Day 9:** Build a Hinglish test set of 30 questions (15 easy, 15 hard) and save as CSV/JSON.
- **Day 10:** Measure response time (latency) and word/token counts for both models on 5 Hinglish prompts.

## Week 3: Rule-Based Router & Hinglish Signals
- **Day 11:** What makes a Hinglish prompt "easy" vs. "hard"? (length, code, multi-step words).
- **Day 12:** Write a simple rule-based complexity scorer in Python.
- **Day 13:** Connect the scorer to route easy prompts → small model, hard prompts → strong model.
- **Day 14:** Simulate "money saved" using real-world API price rates (in ₹) vs. always using the strong model.
- **Day 15:** Write unit tests (`pytest`) for your rule-based router.

## Week 4: SQLite Database & Logging
- **Day 16:** Intro to SQLite — creating a `router_logs.db` file and a `requests` table.
- **Day 17:** Insert every routed prompt, chosen model, latency, and estimated cost into SQLite.
- **Day 18:** Write SQL queries to calculate total requests, average cost, and savings %.
- **Day 19:** Add a simple quality rating column (`1–5`) so you can score answers.
- **Day 20:** Export SQLite logs to CSV and inspect your first cost-vs-quality numbers.

## Week 5: Machine Learning Router with scikit-learn (Part 1)
- **Day 21:** Why ML routing? Limits of `if/else` rules on messy Hinglish.
- **Day 22:** Expand your Hinglish dataset to ~100–150 labeled prompts (`easy` vs. `hard`).
- **Day 23:** Intro to `TF-IDF` (`TfidfVectorizer`) — turning Hinglish text into numbers.
- **Day 24:** Train a `LogisticRegression` classifier to predict `easy` vs. `hard`.
- **Day 25:** Evaluate accuracy, confusion matrix, and false-easy errors (sending hard prompts to weak models).

## Week 6: Machine Learning Router (Part 2) & Quality Trade-off
- **Day 26:** Tune confidence threshold (e.g., only use cheap model if confidence ≥ 75%).
- **Day 27:** Save and load the trained model with `joblib`.
- **Day 28:** Evaluate "Quality Lost" — compare cheap model answers vs. strong model answers on a 20-prompt test set.
- **Day 29:** Plot the Cost Saved vs. Quality Lost curve.
- **Day 30:** Integrate the ML router into your main Python router with rule-based fallback.

## Week 7: FastAPI Backend
- **Day 31:** Intro to APIs and FastAPI — creating your first `/health` endpoint.
- **Day 32:** Build `POST /route` using Pydantic request/response models.
- **Day 33:** Connect `POST /route` to your ML router + Ollama + SQLite logger.
- **Day 34:** Build `GET /stats` to return total money saved (₹), model split, and avg quality.
- **Day 35:** Test all API endpoints with FastAPI's `/docs` (Swagger UI) and `pytest`.

## Week 8: Streamlit Dashboard
- **Day 36:** Intro to Streamlit — creating a basic page with a text input and button.
- **Day 37:** Connect Streamlit to your FastAPI `/route` endpoint to display the chosen model and answer.
- **Day 38:** Show live KPI cards: Money Saved (₹), Savings %, and Quality Score.
- **Day 39:** Add charts (bar/line charts of Easy vs. Hard split and Cost vs. Quality trade-off).
- **Day 40:** Add a "Rate This Answer" button in Streamlit that updates SQLite.

## Week 9: Polish, Edge Cases & Testing
- **Day 41:** Handle Ollama errors gracefully (timeouts, model not found, empty input).
- **Day 42:** Add Hinglish-specific preprocessing (normalizing common spelling variants like *kya/kia*, *hai/h*).
- **Day 43:** Add a `.env.example` and configuration file (no secrets committed!).
- **Day 44:** Write end-to-end integration tests.
- **Day 45:** Clean up code, docstrings, and `README.md` with architecture diagram & screenshots.

## Week 10: Docker & Free Deployment
- **Day 46:** Intro to Docker — write a `Dockerfile` for the FastAPI + Streamlit app.
- **Day 47:** Write `docker-compose.yml` to run the app cleanly.
- **Day 48:** Test the full containerized app locally.
- **Day 49:** Deploy demo (e.g., Streamlit Community Cloud or Hugging Face Spaces — free tier, mock/lightweight mode if Ollama isn't hosted).
- **Day 50:** Final project walkthrough, resume bullet points, and graduation review!
