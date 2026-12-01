# Cult Product Health

Bring ratings, customer reviews, returns and support tickets together in one local dashboard. Cult Product Health helps product teams spot recurring issues, investigate changes in customer feedback and trace returns figures back to their source rows.

The application combines a Streamlit dashboard with a Python pipeline. It can collect reviews from configured Amazon and Flipkart listings, import an Excel workbook or Google Sheet, and use an AI classifier and a second model check to categorize review issues. Alerts highlight events such as low-rated reviews, rating changes, safety mentions and return spikes.

## What you can explore

- **Product health:** compare product scores, ratings, trends and return reasons.
- **Customer feedback:** browse reviews, see issue categories and check the evidence behind AI labels.
- **Returns and support:** investigate approved and pending returns, warehouse returns and tickets.
- **Data quality:** inspect mapping issues and failed checks before trusting an import.
- **Alerts:** see changes that may need attention, with optional desktop or external notifications.

The pipeline checks data before publication. Failed checks leave the previous published snapshot in place; warnings can still be published. Amazon and Flipkart collection depends on the sites' availability and page layouts, and AI labels need human review when uncertain.

## Get started

Requirements: Python 3.12 or newer, [uv](https://docs.astral.sh/uv/), and access to the private configuration and data if you want to use the real dashboard. Clone this repository and install dependencies:

```bash
git clone https://github.com/yatharthtripathi-hub/cult-product-health.git
cd cult-product-health
uv sync
uv run playwright install chromium
```

To explore with synthetic data on a **fresh clone**, create the sample workbook, import it and start the dashboard:

```bash
uv run python tests/make_fixture.py
uv run cultph --config config.example.yaml sync
uv run streamlit run app/dashboard.py
```

Open http://localhost:8501. The sample sync publishes to the local dashboard database, so do not run it in an existing installation whose real snapshot you want to keep. It does not require an API key or marketplace login.

For real data, follow [SETUP.md](SETUP.md) and the [operator guide](docs/Cult%20Product%20Health%20-%20Operator%20Guide.pdf). The repository contains example configuration only; real product mappings, workbooks, database history and credentials must be supplied separately and kept private.

## Run and maintain

```bash
uv run cultph setup                       # enter or update keys and notification settings
uv run cultph doctor                      # check local readiness
uv run cultph doctor --live               # test live connections; makes AI API calls
uv run cultph run                         # sync data, collect reviews, label and check alerts
uv run streamlit run app/dashboard.py     # open the dashboard
uv run cultph watch --every 60            # repeat refreshes while this terminal is open
uv run pytest                             # run the test suite
```

On macOS, `uv run cultph schedule --every 60` generates service files and prints the separate installation commands. Scheduled refreshes only run while the computer is awake. Amazon review collection may require `uv run cultph amazon-login` with a dedicated account. The operator guide covers listings, Google Sheets, alerts, phone access and troubleshooting.

## AI and data privacy

Configure `ai.provider`, `classifier_model` and `judge_model` in `config.private.yaml`; enter the matching API key with `uv run cultph setup`. For OpenAI, the key is `OPENAI_API_KEY`. The application sends each review's rating, title and text, along with the issue taxonomy and instructions, to the selected provider for classification and verification. API usage incurs provider charges. Entering a value at an existing `(set)` prompt replaces it; pressing Enter keeps it.

Keep `config.private.yaml`, `data/`, workbooks, session files, tokens and keys out of Git. The supplied `.gitignore` excludes these paths, but check your changes before committing. The dashboard is intended for local or appropriately protected access because its data can contain sensitive business and order information.

## More documentation

- [Operator guide (PDF)](docs/Cult%20Product%20Health%20-%20Operator%20Guide.pdf) — everyday use, maintenance and troubleshooting.
- [Setup guide](SETUP.md) — accounts, data sources and deployment steps.
- [Design and project plan](PLAN.md) — architecture, checks and implementation notes.
