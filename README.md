# Text-to-SQL-Agent-Insightly

# Insightly Lite

Ask questions about an online clothing shop's data in plain English. Get the answer, a chart, and the steps behind it.

## What is this project?

Insightly Lite is a chat app for shop data. You type a question like *"What was our revenue in 2023?"* or *"Show monthly sales as a line chart."* The app reads the shop database, runs the right query, and gives you a clear answer.

- **Real numbers.** Every answer comes from a real database query, so the numbers are not guessed.
- **Charts.** Ask for a chart and you get an interactive chart with short notes on the highest, lowest, and trend.
- **Follow-up questions.** You can say *"now compare that by category"* and the app understands what "that" means.
- **Safe.** The app can only read data. It cannot change or delete anything.

## Use cases

- **Sales check:** "How much did we sell last month?"
- **Top products:** "Which 10 categories made the most money in 2023?"
- **Trends:** "Show orders per month as a line chart."
- **Customers and stock:** "How many customers ordered more than once?" or "How much stock is left?"
- **Quick chat:** Greetings and questions about what the app can do.

## Cost

The app uses **Claude Haiku 5.5** for every agent. Prices for this model:

- Input: $0.10 per 1 million tokens
- Output: $0.50 per 1 million tokens

Average cost per question (measured on 16 test tasks):

| Question type | Average cost |
|---|---|
| Data question (Analyst) | about $0.0005 |
| Chart question (Chart agent) | about $0.0009 |
| Simple chat (Assistant) | about $0.0001 |

The router and memory summary are small extra costs:

- **Router** (decides which agent answers): about $0.0002 per question
- **Memory summary** (runs only after 6 turns in one chat): about $0.0006 each time it runs

**Example:** 1,000 questions a day, with 25% of them charts, costs about **$0.60 per day** or **$18 per month**.

Set `LLM_MODEL` in `.env` to change the model. Prices for other models are in `app/config.py`.

## Architecture

### How a question flows

1. **You ask a question** in the web app.
2. **The Router** reads the last few messages and picks one path: `data`, `chart`, or `chat`.
3. **The right agent answers:**
   - **Analyst agent**: answers number questions with SQL.
   - **Chart agent**: draws a chart and writes 2 to 3 insight points.
   - **Assistant**: replies to greetings and simple questions. It never touches the database.
4. **The agent uses tools** in a loop until it has an answer. If a query has an error, the agent fixes it and tries again.
5. **Memory saves the turn** and keeps the chat short by summarizing old messages.
6. **You see the answer**, the chart (if any), which agent answered, the cost, the time, and every SQL step.

### The agents

| Agent | Job | Tools |
|---|---|---|
| Router | Picks `data`, `chart`, or `chat` | None |
| Analyst | Answers number questions with real SQL | `get_schema`, `lookup_metric`, `run_sql` |
| Chart agent | Draws Plotly charts and explains them | `get_schema`, `lookup_metric`, `run_sql`, `make_chart` |
| Assistant | Greets users and explains what the app does | None |
| Memory | Summarizes old messages in long chats | None |

### The tools

- **`get_schema`**: lists every table and column, and how dates are stored.
- **`lookup_metric`**: finds the official meaning of a business term such as "net revenue." This is the search step that helps the agent use the right definition.
- **`run_sql`**: runs one `SELECT` query on the database and returns up to 50 rows.
- **`make_chart`**: runs a query and draws a chart.

### Safety rules

- Only `SELECT` queries are allowed.
- The database opens in read-only mode.
- Each query stops after 60 seconds.

### Memory

- **Full history on disk:** every message and chart is saved per chat in `data/memory.db`, so chats survive restarts.
- **What the model sees:** the last 6 turns word for word, plus a short summary of older turns.

### Data setup

On the first start, the app loads the CSV files in `data files/` into a SQLite database. This takes about 3 minutes for 3.3 million rows. After that, the app starts in seconds.

## Tech stack

- **LangGraph**: runs the agents and the router
- **Claude Haiku 5.5**: the language model
- **FastAPI**: the API
- **Streamlit**: the web app
- **Plotly**: interactive charts
- **SQLite**: the database
- **Docker**: runs everything together

## How to run

You need Docker Desktop and an Anthropic API key (an OpenAI or Groq key also works).

1. Copy the example settings file and add your key:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and paste your key after `ANTHROPIC_API_KEY=`.
2. Start the app:
   ```bash
   docker compose up --build
   ```
3. Open **http://localhost:8501** in your browser. The first start takes a few minutes while the data loads.

If ports 8000 or 8501 are busy, set other ports before starting:

```bash
API_PORT=8100 UI_PORT=8601 docker compose up
```

To load new data, replace the CSV files in `data files/`, then run `docker compose down`, delete `data/shop.db`, and start again.

## Testing

```bash
# Free checks: data cleaning, tools, charts, memory
docker compose exec api python tests/backtest.py

# Real AI tests (costs about 3 cents)
docker compose exec api python -m evals.run
```

