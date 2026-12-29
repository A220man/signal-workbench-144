# signal-workbench-144

Skills, prompts, and scripts used to build and reproduce Gemini model demos

## Installation

Install the agent CLI and required dependencies:

```bash
# Agent CLI
pip install agent-cli

# Skill: deep-research
# Prompt-only skill, no additional runtime prerequisites

# Skill: gemini-frontend-design
# Prompt-only skill, no additional runtime prerequisites

# Skill: nano-banana-parallax
# Requires Node.js >= 22.0.0
cd skills/nano-banana-parallax/scripts
npm install
npx playwright install chromium

# Skill: research-visuals
# Requires Python 3 and GEMINI_API_KEY environment variable
# Optional: use scripts/nb3.py helper for pipeline execution
cd skills/research-visuals/scripts
pip install -r requirements.txt
```

## Prerequisites

The following runtime prerequisites apply to two skills:

1. **nano-banana-parallax**: Node.js >= 22.0.0
   - Declares `"engines": {"node": ">=22.0.0"}` in `skills/nano-banana-parallax/scripts/package.json`
   - Dependencies: `@google/genai`, `playwright`, `sharp`
   - Requires `npx playwright install chromium`

2. **research-visuals**: Python 3 + GEMINI_API_KEY
   - Bundled helper `scripts/nb3.py` ("Python 3 stdlib only; requires `GEMINI_API_KEY`")
   - Python dependencies listed in `skills/research-visuals/scripts/requirements.txt`

---

For questions and issues, see the project repository.
