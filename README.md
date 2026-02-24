## Engineering Team with CrewAI

Welcome! This project is a small but powerful demo of how to use the **CrewAI agentic framework** to spin up an **autonomous engineering team** that can take a high‑level product idea and turn it into:

- **A backend Python module**
- **A simple Gradio frontend**
- **Unit tests for the backend**

…all coordinated by AI agents working together.

The example that ships with this repo is a **trading simulation account management system** – but the structure is meant to be reusable for other applications you want to build.

---

### What this project does

At a high level, you give the system a set of **requirements** (for example, the trading account system defined in `main.py`). From there, an engineering “crew” of AI agents collaborates to:

- **Design the backend**: an Engineering Lead agent produces a detailed design for a single Python module.
- **Implement the backend**: a Backend Engineer agent writes the actual Python code that implements the design.
- **Build a frontend**: a Frontend Engineer agent creates a simple Gradio UI that talks to the backend.
- **Write tests**: a Test Engineer agent generates unit tests for the backend module.

All of this coordination is defined using CrewAI’s `Crew`, `Agent`, and `Task` abstractions in `engineering_team/crew.py` and the YAML configs under `config/`.

---

### How the crew is structured

The crew is defined in `engineering_team/crew.py` using the `@CrewBase` pattern:

- **Agents (`config/agents.yaml`)**
  - **engineering_lead**: turns your high‑level requirements into a detailed backend design, including class and method signatures.
  - **backend_engineer**: writes a self‑contained Python module (e.g., `accounts.py`) that fulfills the design and requirements.
  - **frontend_engineer**: builds a `Gradio` UI (`app.py`) that uses the backend class.
  - **test_engineer**: writes `pytest`‑style unit tests for the backend module (e.g., `test_accounts.py`).

- **Tasks (`config/tasks.yaml`)**
  - **design_task** → run by the engineering lead; outputs a markdown design file under `output/{module_name}_design.md`.
  - **code_task** → run by the backend engineer; outputs the backend module under `output/{module_name}`.
  - **frontend_task** → run by the frontend engineer; outputs a Gradio app as `output/app.py`.
  - **test_task** → run by the test engineer; outputs a test module as `output/test_{module_name}`.

The tasks are executed **sequentially** by the crew so that each agent can build on the output of the previous one.

---

### Entry point and example scenario

The main script is `src/engineering_team/main.py`. It:

- Defines example **requirements** for a trading‑style **account management system** (deposits, withdrawals, share transactions, portfolio value, P&L, etc.).
- Sets `module_name` (e.g., `accounts.py`) and `class_name` (e.g., `Account`).
- Builds the crew via `EngineeringTeam().crew()` and kicks it off with those inputs.
- Ensures an `output/` directory exists for all generated artifacts.

So when you run the project, you are effectively asking the crew:

> “Given these requirements, design and implement a backend module, build a simple frontend for it, and generate tests.”

---

### How to run it

You’ll need **Python 3.10–3.12** and the dependencies listed in `pyproject.toml`.

- **Install dependencies** (from the project root):

```bash
pip install -e .
```

- **Run the crew** using the console script defined in `pyproject.toml`:

```bash
engineering_team
```

Or directly via Python:

```bash
python -m engineering_team.main
```

When it finishes, check the `output/` directory for:

- `{module_name}_design.md` – the detailed design
- `{module_name}` – the generated backend Python module
- `app.py` – the generated Gradio UI
- `test_{module_name}` – the generated tests

---

### Adapting it to your own app

If you want to repurpose this crew for a different application (for example, a todo app, a booking system, or an internal tool), you primarily change:

- **`requirements`** in `main.py` – describe, in natural language, what you want the system to do.
- **`module_name` and `class_name`** in `main.py` – how you want the backend module and its main class to be named.

The rest of the pipeline (design → code → frontend → tests) can stay the same, as long as the new requirements still describe a system that can live in a single Python module.

If you need more specialized behavior, you can also:

- Tweak the **agent prompts** in `config/agents.yaml`.
- Update the **task descriptions and outputs** in `config/tasks.yaml`.

---

### Tech stack

- **CrewAI**: coordinates the agents and tasks (`crewai[tools]`).
- **Python**: backend implementation and orchestration.
- **Gradio**: quick web UI for demonstrating the generated backend.

---

### Credits

This project is an output from **Ed Donner’s Agentic Course**, adapted and extended for personal experimentation and learning.

