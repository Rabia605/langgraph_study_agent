<h1 align="center">Smart Study & Academic Research Agent</h1>

<p align="center">
  A LangGraph agent that researches, explains, calculates, plans, and takes notes for your studies.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/LangGraph-Agent-1C3C3C?style=for-the-badge" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-Tools-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/Groq-gpt--oss--120b-F55036?style=for-the-badge" alt="Groq" />
  <img src="https://img.shields.io/badge/Tavily-Search-4B5EFC?style=for-the-badge" alt="Tavily" />
  <a href="https://colab.research.google.com/drive/1Mjp3kr5Luy3m-vgbwTgMq7OFRTHQDQ7V">
    <img src="https://img.shields.io/badge/Open%20in-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open in Colab" />
  </a>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tools](#tools)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Example Prompts](#example-prompts)
- [Project Structure](#project-structure)
- [Design Notes](#design-notes)
- [Possible Improvements](#possible-improvements)
- [Author](#author)

---

## Overview

Scholar is a tool-using study assistant built on LangGraph. It sits between a student and six tools: live web search, encyclopedic background, safe arithmetic, date and time, persistent notes, and a study plan generator. The agent decides which tool to call, reads the result, and keeps going until it can give a grounded answer.

It was built for the study and academic learning domain. A single conversation can cover finding current education news, explaining a concept such as spaced repetition, working out how many days remain in the month, and saving a summary to notes.

---

## Features

- **Six tools** wired into one agent, each with a clear job and a matching rule in the system message
- **Conversation memory** through LangGraph `MemorySaver`, scoped per `thread_id`
- **Token streaming** so answers appear as they are generated
- **System message** that defines the agent's personality and when to use each tool
- **Safe calculator** built on Python's `ast` module, with no use of `eval()`
- **Persistent notes** stored in a local JSON file, written atomically
- **Timezone aware** date and time lookups for any IANA timezone

---

## Tools

| # | Tool | Purpose |
|---|------|---------|
| 1 | `tavily` (Tavily Search) | Real-time information with source links |
| 2 | `wikipedia` | Background knowledge and definitions |
| 3 | `calculator` | Multi-step math through an AST evaluator |
| 4 | `get_current_datetime` | Current date, day, time, and days left in the month |
| 5 | `notes_manager` | Save, list, search, and delete study notes |
| 6 | `study_plan_generator` | Chapters per day, total hours, and Pomodoro blocks |

**Calculator.** Supports `+ - * / // % **`, unary signs, the constants `pi` and `e`, and the single-argument functions `sqrt`, `abs`, `round`, `log`, `log10`, `sin`, `cos`, and `tan`. Anything else is rejected.

**Notes manager.** Notes are saved to `rabia_study_notes.json` with an id, title, content, and UTC timestamp. Search matches against both title and content.

**Study plan generator.** Takes a subject, number of chapters, days available, and daily hours. It returns chapters per day, total study time, hours per chapter, and the number of 25 minute focus and 5 minute break blocks per day.

---

## Architecture

The graph is a standard ReAct loop:

~~~text
START -> agent -> (tool call?) -> tools -> agent -> ... -> END
~~~

- `agent` prepends the system message to the conversation and calls the LLM with all six tools bound.
- `tools_condition` routes to `tools` when the model requests a tool, and to `END` otherwise.
- `tools` runs the requested tool through `ToolNode` and returns the result to `agent`.
- `MemorySaver` checkpoints state so each `thread_id` keeps its own history.

---

## Tech Stack

| Component | Choice |
|-----------|--------|
| Orchestration | LangGraph |
| Tool framework | LangChain |
| LLM | `openai/gpt-oss-120b` served by Groq (`temperature=0`) |
| Web search | Tavily (`langchain-tavily`, 3 results) |
| Knowledge base | Wikipedia (top 1 result, 1200 characters) |
| Runtime | Google Colab (also runs locally) |

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- A [Groq](https://console.groq.com) API key
- A [Tavily](https://tavily.com) API key

### Run in Google Colab

1. Open the notebook with the Colab badge above.
2. Add two secrets in the Colab sidebar (the key icon) and enable notebook access for both:
   - `GROQ_API_KEY`
   - `TAVILY_API_KEY`
3. Run all cells from top to bottom.

### Run locally

Install the dependencies:

~~~bash
pip install -q langgraph langchain langchain-groq langchain-tavily langchain-community wikipedia
~~~

Set your keys as environment variables:

~~~bash
export GROQ_API_KEY="your-groq-key"
export TAVILY_API_KEY="your-tavily-key"
~~~

The notebook reads keys with `google.colab.userdata`. For a local run, remove that import and the two `userdata.get(...)` lines, and rely on the environment variables above. The `!pip install` line and the graph image display (`IPython.display`) also assume a notebook environment.

---

## Usage

The `chat` function streams the agent's reply and keeps memory per thread:

~~~python
chat("Create a study plan for Software Engineering: 6 chapters, 11 days available, 2.5 hours daily.",
     thread_id="test-study-plan")
~~~

Reuse the same `thread_id` to continue a conversation. Use a new one to start fresh.

The last cell of the notebook starts an interactive loop:

~~~python
while True:
    user_input = input("Rabia: ")
    if user_input.lower() == "exit":
        break
    print("Scholar: ", end="")
    chat(user_input, thread_id="main")
    print()
~~~

Type `exit` to stop.

---

## Example Prompts

**Challenge scenario (one conversation, four tools):**

~~~text
Search for the latest news in my field (education technology and AI study tools),
explain the main concept (spaced repetition) using Wikipedia, calculate how many days
are left until the end of this month in Asia/Karachi, and save a summary to my notes.
~~~

**Study plan:**

~~~text
Create a study plan for Software Engineering: 6 chapters, 11 days available, 2.5 hours daily.
~~~

**Notes search:**

~~~text
Search my notes for 'spaced repetition' or 'AI' and list what you found.
~~~

**Memory check:**

~~~text
Hi, my name is Rabia Noreen and I am preparing for my final exams.
What is my name and what am I preparing for?
~~~

---

## Project Structure

~~~text
.
├── Rabia_Noreen_Study_Research_Agent_LangGraph.ipynb   # Main notebook
├── rabia_study_notes.json                              # Created on first saved note
└── README.md
~~~

The notebook is organized into these sections:

1. Install and API keys
2. State
3. LLM
4. Tools (all six)
5. System message
6. Graph with memory
7. Chat function with streaming
8. Challenge scenario
9. Individual tool tests
10. Memory test
11. Interactive chat

---

## Design Notes

- **No `eval()`.** The calculator parses the expression into an AST and walks only whitelisted node types, so arbitrary code cannot run through it.
- **Atomic note writes.** Notes are written to a temp file and moved into place with `os.replace`, which avoids a half-written JSON file if a write is interrupted.
- **Grounded answers.** The system message requires source URLs for Tavily results and forbids invented facts.
- **Memory scope.** `MemorySaver` keeps history in RAM only. Conversation memory is lost when the runtime restarts, while saved notes persist on disk.

---

## Possible Improvements

- Swap `MemorySaver` for a persistent checkpointer such as SQLite so conversations survive restarts
- Generate note ids from the highest existing id instead of the note count, so ids stay unique after deletions
- Add a human-in-the-loop confirmation step before destructive actions such as deleting a note
- Expand the study plan generator to output a day-by-day calendar

---

## Author

**Rabia Noreen**
Software Engineer | Building with AI & ML

[GitHub](https://github.com/Rabia605) | [LinkedIn](https://www.linkedin.com/in/rabianoreen)
