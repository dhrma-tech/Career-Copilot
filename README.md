<p align="center">
  <a href="#run-locally">
    <img src="docs/readme/hero.webp" alt="Career Copilot: the words Career Copilot and the line A personal AI roadmap for your career and studies, next to a screenshot of the landing page, Chart Your Course to Success." width="100%">
  </a>
</p>

<h1 align="center">Career Copilot</h1>

<p align="center">
  <b>A personal AI roadmap for your career and studies.</b><br>
  <a href="#run-locally"><b>Run it locally →</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a>
</p>

<p align="center">
  <img alt="Express + Groq" src="https://img.shields.io/badge/Express-Groq-2563eb?style=flat-square&labelColor=111827">
  <img alt="Hackathon project" src="https://img.shields.io/badge/built_for-a_hackathon-2563eb?style=flat-square&labelColor=111827">
  <img alt="Status: kept for record" src="https://img.shields.io/badge/status-kept_for_record-8a8f98?style=flat-square">
</p>

<!-- product-summary:start -->
Career Copilot is a one-stop career and education advisor for students, built for a hackathon. You enter your name, education branch and interests, and it generates a step-by-step career roadmap and **3 to 4** recommended online courses, next to a simple task list that stays in your browser. It is kept here as a record of that project.
<!-- product-summary:end -->

![Career Copilot: the landing page with the gradient Career Copilot wordmark, the headline Chart Your Course to Success. and a Get Started for Free button.](docs/readme/screenshot-main.webp)

## What it does

| Feature | What you get |
| --- | --- |
| **Onboarding** | Collects your name, education branch and interests. |
| **Roadmap** | A step-by-step career roadmap tailored to your profile, each step with a title and a short, encouraging description. |
| **Courses** | **3 to 4** online courses with a platform, why each is useful and a difficulty level, each linking to a search for it. |
| **Tasks** | A simple to-do list saved in localStorage. |
| **UI** | A clean, responsive layout for phones and desktops. |

## Run locally

Needs Node.js and npm, and a Groq API key.

```bash
git clone https://github.com/dhrma-tech/Career-Copilot.git
cd Career-Copilot
npm install
```

Create a `.env` file in the root (never commit it). The server reads the Groq key from a variable named `GOOGLE_API_KEY`:

```bash
GOOGLE_API_KEY=your-groq-api-key
```

```bash
npm start                 # API on http://localhost:3000 (POST /generate)
```

Then open `index.html` in your browser. The dashboard sends its requests to the hosted backend URL in `dashboard.js`; to use your local server, change it to `http://localhost:3000/generate`.

## How it works

The static frontend (`index.html`, `dashboard.html`, `script.js`, `dashboard.js`, `style.css`) stores your profile in localStorage and posts it to `POST /generate` with a type, `roadmap` or `courses`. The Express server in [`server.js`](server.js) builds a prompt for that type and asks Groq (`llama-3.1-8b-instant`) to answer as ready-to-insert HTML cards, which the dashboard drops into the matching tab.

| Layer | Tech |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| AI | Groq via `groq-sdk` (earlier versions used Google Gemini 1.5 Flash) |
| Storage | Browser localStorage for tasks and the user session |

## Limits

- Kept for the record: not maintained.
- The hosted backend on Render (`career-copilot-backend-u39g.onrender.com`) no longer responds, so the dashboard only works against a local server.
- The API key variable is named `GOOGLE_API_KEY` even though it holds a Groq key.
- AI output is inserted as HTML without sanitising it.

## Credits

Built by **Dharmaraj Aparadh** ([@dhrma-tech](https://github.com/dhrma-tech)).

## License

No license has been chosen yet: all rights reserved until the owner adds one.
