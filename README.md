# Project Overview
## TechJam Track 5 Submission — Conversational Shopping Agent

This project implements a lightweight conversational search shopping agent for recommending products from a product catalogue.

The agent is designed to support multi-turn conversations rather than treating each user message as an independent search query. It maintains session-level state, accumulates useful terms from the conversation, extracts budget constraints, retrieves relevant products using SQLite FTS5, and asks targeted clarification questions to progressively refine the user's preferences.

The implementation is fully offline and has no LLM dependency. Product search is performed using an in-memory SQLite database with FTS5 full-text search and BM25 ranking.


## Setup & Installation Instructions

Requirements: **Python 3.10+**. No third-party packages — `requirements.txt`
is present for completeness but has nothing to install.

```bash
git clone <this-repo-url>
cd <repo-folder>
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt   # no-op; listed for reproducibility
```

## Steps to Reproduce Results 
### Organizer-provided files (not included within this repo)

This repo does **not** include the product catalog or the evaluation 
harness — both are organizer-owned and provided separately outside
this repository.

**Evaluation harness:** https://github.com/TechJam2026/techjam-conversational-search

**Product catalog:** https://github.com/TechJam2026/techjam-conversational-search/releases/tag/participant-kit 

`agent.py`'s `Agent` class defaults to `data/catalog.jsonl` as the catalog
path (configurable via the constructor if placed elsewhere).

### Reproducing the results

Following the organizer's setup process and complete set up of the evaluator and catalog.Replace the default `agent.py` in the `starter` folder with the one provided in the FRENS repo, and move `run_agent.py` () to the same directory.

With the organizer's `evaluator/` and `data/catalog.jsonl` in place:

```bash
python3 -m evaluator.local_evaluator
```

This runs the agent against the organizer's 200-sample public development
set and prints the scoring JSON. Expected output on the current `agent.py`:

```json
{
  "recommended_technical_score": 0.677049,
  "hit_rate_at_10": 0.795
  "mrr": 0.485829,
  "mttc": 4.31
}
```

(Exact evaluator invocation/flags may differ slightly depending on how the
organizer packages `evaluator/` for you — check its own `--help` output if
the command above doesn't match.)

### Running The Agent Manually Via A CLI
`run_agent.py` is a Command-Line Interface (CLI).
With `run_agent.py` in the same directory as the agent, run the former file. It will simulate an actual conversation with our written agent by receiving your user input, and generating recommendations turn by turn, demonstrating its functionality beyond the statistics that the evaluator shows. 


## Limitations & What We'd Improve With More Time 

### Main features

* **Multi-turn conversational state**

  * User requirements are accumulated across turns.
  * Up to 40 unique search terms are retained.
  * Each session maintains its own state.

* **Full-text product retrieval**

  * Product titles, categories, features, details, store information, and descriptions are indexed.
  * SQLite FTS5 with Unicode-aware tokenization is used for retrieval.

* **BM25 relevance ranking**

  * Search results are ranked using SQLite's `bm25()` scoring function.
  * Different product fields are given different weights, with the title receiving the strongest weight.

* **Budget extraction**

  * The agent recognises common budget expressions such as `under $50`, `up to $100`, `budget 80`, and `$30`.
  * Products within the user's budget are prioritised over products exceeding it.

* **Active clarification**

  * The agent asks about attributes such as category, material, colour, budget, size, style, use case, features, and brand.
  * Clarification follows a fixed priority order and stops after turn 7, allowing later turns to focus on producing best-effort recommendations.

* **Handling clarification deflection**

  * If the user explicitly indicates that they have no preference and asks the agent to use its judgement, the previously asked attribute can be asked again rather than being permanently marked as answered.

---

## Setup and Installation

### Requirements

The implementation uses Python's standard library. No external Python packages or API keys are required.

Python must have SQLite compiled with **FTS5 support**, since the agent creates an FTS5 virtual table during startup.

### Project structure

The expected catalogue location is:

```text
project/
├── ref-agent.py
└── data/
    └── catalog.jsonl
```

The agent defaults to loading:

```text
data/catalog.jsonl
```

but a different catalogue path can be supplied when constructing the `Agent`.

### Installing

Clone or copy the project into a local directory and ensure that the product catalogue is available at `data/catalog.jsonl`.

No `pip install` step is necessary for the agent itself because it only uses Python's standard library.

For example:

```bash
python --version
python ref-agent.py
```

> Note: `ref-agent.py` contains the agent implementation itself. A separate driver/evaluation script may be required to instantiate the agent and conduct a conversation, depending on the evaluation environment.

---

## How the Agent Works

The overall pipeline is:

```text
User message
     │
     ▼
Tokenisation + stopword removal
     │
     ▼
Accumulate terms in session state
     │
     ├── Extract budget constraint
     │
     ▼
SQLite FTS5 retrieval
     │
     ▼
BM25 ranking
     │
     ▼
Candidate pool
     │
     ▼
Budget-aware ordering
     │
     ▼
Return top-k recommendations
     │
     ▼
Ask next clarification question
```

### 1. Query processing

Incoming messages are converted into lowercase alphanumeric terms. Common stopwords are removed before the terms are added to the session state.
Up to 40 terms from previous turns are retained, allowing the agent to search using information gathered throughout the conversation. This prevents the query from growing indefinitely and to ensure responsiveness and relevance.

### 2. Product indexing

At startup, the catalogue is loaded into an in-memory SQLite database.

The searchable fields are:

* title
* categories
* features
* details
* store
* description

The product's `parent_asin` is stored as the identifier, while price is stored separately in `product_meta`.

### 3. Retrieval and ranking

The accumulated terms are combined into an OR-based FTS5 query.

The system retrieves up to 50 candidates and ranks them using BM25. The title, categories, features, details, store, and description fields receive different ranking weights. Only the top `k` results are returned to the caller.

### 4. Budget handling

When a budget is detected, the candidate results are divided into:

1. Products with no known price or a price within the budget.
2. Products whose price exceeds the budget.

The first group is placed before the second group. This means the implementation prioritises budget-compliant products but does not completely discard over-budget products.

### 5. Clarification strategy

The agent uses a predefined sequence of attributes:

```text
other
category
material
color
budget
size
style
use_case
feature
brand
```

This ordering deliberately opens with the most open-ended question, inviting a longer and richer reply, which then goes through full attribute extraction and can capture several attributes from one exchange. 
It asks at most one clarification question per turn and stops actively asking questions after turn 7.
If recommendations are already available, the response combines the recommendations with the clarification question:

> "Here are some options that might work so far."

Otherwise, it simply asks the relevant question.

---

## Limitations and Future Improvements

Although the implementation provides a simple and deterministic conversational shopping pipeline, there are several areas that could be improved.

### 1. Limited natural-language understanding

The agent relies on regular expressions and tokenisation rather than semantic language understanding. For example, budget extraction is based on a fixed collection of regular-expression patterns. This means that more complex expressions, implicit preferences, negations, synonyms, and nuanced user requirements may not be interpreted correctly.

The retrieval system is also lexical. Products that use different terminology from the user's query may not rank highly even if they are semantically relevant.

**Improvement:** Use an LLM or a dedicated natural-language understanding component to convert each user message into structured preferences and constraints. It may also be possible to introduce embedding-based retrieval or a hybrid BM25 + semantic retrieval system.

### 2. Accumulated terms are treated mostly independently

The search query is constructed by OR-ing accumulated terms. Consequently, the system does not explicitly model relationships between preferences.

For example, a user saying:

```text
I want a small black backpack, but not leather.
```

does not result in a structured representation such as:

```text
category = backpack
size = small
color = black
material != leather
```

**Improvement:** Extract structured positive and negative constraints and apply them separately during retrieval and ranking.

### 3. Clarification questions are fixed

The clarification policy uses a predefined attribute order. It does not dynamically determine which question would provide the most useful information for improving the recommendations.

**Improvement:** Select the next question to maximise expected information gain.

### 4. Budget handling is a soft preference rather than a hard constraint

Products over the budget are moved after budget-compliant products instead of being removed entirely. This may be undesirable when the user explicitly says that the budget is a hard maximum.

**Improvement:** Distinguish between hard constraints (`must be under $50`) and soft preferences (`ideally under $50`).

### 5. Limited personalisation

Although `SessionState` stores a `user_profile`, the current retrieval logic does not visibly use the profile when constructing the search query or ranking results.

**Improvement:** Incorporate persistent user preferences into retrieval and ranking where appropriate.

### 6. No explicit explanation of recommendations

The returned recommendations contain only product identifiers. The system therefore does not explain why a particular product was recommended.

**Improvement:** Return relevant product attributes and generate concise explanations.

### 7. No evaluation or learning loop

The current implementation does not update its ranking strategy based on user feedback.

**Improvement:** Track clicks, selections, skips, and explicit feedback to evaluate and eventually improve the ranking policy.

---

## Team Member Contributions

This implementation was developed as a team project.

**[Li Xueyi Joanne]**

* Team leader.
* Implemented session state and multi-turn term accumulation.
* Implemented budget extraction and budget-aware result ordering.
* Implemented the clarification-question policy.
* Implemented recovery from clarification deflection.
* Tested and refined the overall agent behaviour.
* Development of README

**[Lee Zhao Kai Damien]**

* Designed the conversational search strategy.
* Implemented the SQLite FTS5 product index.
* Implemented BM25-based candidate retrieval and ranking.
* Tested and refined the overall agent behaviour.
* Implemented functioning CLI `run_agent.py`
* Development of README

**[Feliciano Margaret Elisha Fontanilla]**

* Development of code rationale
* Framed project narrative  and details
* Recording of demonstration video
* Maintained project documentation

**[Katharina Juliani]**

* Drafted code architecture
* Drafted alternative system architecture
* Development of code rationale
* Maintained project documentation


**[Rochelle Lim Siying]**

* Development of code rationale for Devpost
* Framed project narrative and details
* Recording of demonstration video
* Maintained project documentation

Claude AI was used to ideate and iterate on the agent design, in addition to refining and formatting the final code for readability and submission. 

---

## Summary

The final system takes a deliberately lightweight approach to conversational shopping: it combines multi-turn state tracking, lexical full-text retrieval, BM25 ranking, budget extraction, and active clarification without requiring an external LLM or online service.

The main trade-off is simplicity and reproducibility versus richer natural-language understanding. The implementation is deterministic and easy to run offline, but a more sophisticated version could improve substantially through structured preference extraction, semantic retrieval, dynamic clarification, hard/soft constraint handling, and feedback-aware ranking.


