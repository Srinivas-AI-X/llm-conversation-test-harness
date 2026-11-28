# LLM Conversation Test Harness

A test harness, written in Python with pytest and Playwright, for an app that holds a scored conversation with an LLM.

LLM features fail in ways ordinary UI tests miss: the same input gives different answers, scores drift between runs, and responses arrive slowly, half-formed or not at all. This project tests for those failures directly.

> **Status:** in progress (Dec 2026 to Jan 2027). See [docs/PLAN.md](docs/PLAN.md).

## What it tests

| Suite | What it checks |
|---|---|
| Prompt structure | The prompt sent to the model contains what it should, in the right order |
| Conversation flow | Turns stay on track across a multi-step conversation |
| Scoring robustness | Scores stay consistent across repeated runs and reworded answers |
| Integration | Latency limits, timeouts and malformed model responses are handled |

## Project layout

```
app/          Small scored-conversation app under test (local or free-tier model)
pages/        Page Object Model classes for the app's UI
tests/ui/     Playwright UI tests
tests/api/    API tests
tests/llm/    LLM-specific tests: repeat runs, non-determinism, scoring drift
docs/         Plan and notes
```

## Running the tests

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
pytest
```
