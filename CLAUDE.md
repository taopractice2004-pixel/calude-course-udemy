# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Flask-based web application displaying course information, using a simple MVC-style architecture. No database — all course data is hardcoded in-memory.

## Commands

```bash
# Setup
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Unix/Mac
pip install -r requirements.txt

# Run
python src/app.py              # http://127.0.0.1:5000

# Test
python -m unittest discover -s tests
python -m unittest tests.test_app
python -m unittest tests.test_app.AppTestCase.test_index
```

## Architecture

### Request Flow

`app.py` registers routes via `add_url_rule()` → `views.py` handles logic → renders Jinja2 templates from `src/templates/`.

**Routes:**
- `GET /` → `index()` — homepage with all courses
- `GET /course/<course_id>` → `course()` — detail page; `course_id` is a 1-based index into the `courses` list in `models.py`
- `GET|POST /contact` → `contact()` — contact form with server-side validation

### Data Model

`Course` (in `models.py`) has: `title`, `description`, `instructor`, `duration` (string like "4 weeks"), `topics` (list of strings). The `courses` list contains 4 hardcoded instances. To add a course, append to that list; course URLs use `loop.index` in the template to derive the ID.

### Views and Templates

Views import only `render_template` from Flask — no Flask decorators. `layout.html` is the base template; all pages extend it with `{% block title %}` and `{% block content %}`.

Contact form validation in `views.py` uses regex for email and enforces a 10-character minimum for the address field. Errors are passed as a dict to the template; no JavaScript is used anywhere in the app.

### CSS

`src/static/css/styles.css` uses CSS custom properties (variables) for colors and shadows, grid-based card layouts, and three responsive breakpoints (1024px, 768px, 480px).

## Language Preference

Use Python for any scripting, automation, or tooling tasks — not Bash, Node, or other runtimes.

## Development Workflow

### Unit Tests

Add unit tests for every change and confirm they pass before finishing.

### Verify Changes with Playwright (MANDATORY)

After implementing any new feature:

1. Start the Flask app (`python src/app.py`)
2. Use the Playwright MCP tool to open `http://127.0.0.1:5000`
3. Navigate to and interact with the new feature
4. Take a screenshot and save it to `test-output/` with a descriptive filename (e.g., `feature-name-YYYY-MM-DD.png`)

### GitHub Actions

- `.github/workflows/claude.yml` — triggers Claude Code when an issue comment or PR contains `@claude`
- `.github/workflows/claude-code-review.yml` — runs automated PR review on open/synchronize events
