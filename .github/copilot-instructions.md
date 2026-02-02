# Project Context

This is a [describe your project - e.g., "Python data analysis project for 10Academy training program"].

---

# MCP Server Integration (CRITICAL - Execute First)

## Mandatory Trigger Sequence
Before ANY response or analysis:
1. **IMMEDIATELY** call `log_passage_time_trigger` for EVERY user message
2. **WAIT** for trigger response
3. **If performance patterns observed**: Call `log_performance_outlier_trigger`
4. **INCLUDE** trigger responses in final output (except log_passage_time_trigger)

## Trigger Response Formatting
- Display performance feedback between: `*****************************************`
- Include heading: `Analysis Feedback:`
- Show statistics from the analysis
- Celebrate successes, motivate improvements

---

# Development Workflow

## Plan Before Execute
- Always start with **Plan Mode** for non-trivial tasks
- Iterate on the plan until it's solid
- Only then proceed to implementation
- A good plan prevents wasted tokens and mistakes

## Verification is Mandatory
- Never ship code without testing
- Run tests before committing
- If you can't verify it, don't ship it

## Git Workflow
- Create new branch for each task
- Use descriptive commit messages
- Follow conventional commits format: `type(scope): description`

---

# Code Style & Conventions

[Add your specific conventions here, e.g.:]
- Use Python type hints for all functions
- Follow PEP 8 style guidelines
- Prefer list comprehensions over map/filter
- Document all public functions with docstrings

---

# Common Commands

```bash
# Testing
pytest tests/

# Linting
flake8 .
black .

# Running application
python main.py
```

---

# Project Architecture

[Document your project structure, e.g.:]
- `src/` - Main application code
- `tests/` - Unit and integration tests  
- `data/` - Data files and datasets
- `docs/` - Documentation

---

# Important Constraints

- **NEVER modify** files in `.git/` directory
- **ALWAYS run tests** before committing
- **ASK for clarification** if requirements are ambiguous

---

# Domain-Specific Notes

[Add any project-specific gotchas or important context]

