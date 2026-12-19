# Vishal Kumar — Portfolio

Personal portfolio of **Vishal Kumar**, Applied AI / LLM Engineer at Opkey (Noida, India).

The site is drawn as a metro map: each project is a station and each area of work is a coloured line.

- **Opkey line (production AI):** ORA Pro, ORA Lite, ORA Scraper, AIRM (planner–executor agent), PMO Agent, ERP Agent
- **Web & backend:** Site Data Editor (TypeScript extension), Local LLM chat app (FastAPI + Ollama), product review scraper
- **AI:** LangChain experiments, local LLM chat app
- **Data:** Business Insights 360, Goodcabs analysis, coffee shop sales
- **Python games:** Snake, Alien Invasion

## Resume

[Download Vishal Kumar's resume (PDF)](Vishal_Kumar_AI_Engineer_Resume.pdf). The site links to it from the nav, the hero and the contact section.

## Tech

A single static page (`index.html`) with plain HTML, CSS and JavaScript, no build step. Fonts load from Google Fonts. It has a light/dark theme switch, an animated route map in SVG, and a filterable skills board.

## Designer agent

`.claude/agents/portfolio-designer.md` is a Claude Code agent that knows this site's design system and structure. Run Claude Code in this folder and ask it to use the portfolio-designer agent for any design or content change.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy with GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
The site will be live at `https://epicvishal.github.io/portfolio/`.

## Contact

- LinkedIn: https://www.linkedin.com/in/vishal-chaudhary--/
- GitHub: https://github.com/epicvishal
- Email: vishalcr9028@gmail.com
