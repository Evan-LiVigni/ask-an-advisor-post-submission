# Ask an Advisor

Ask an Advisor is an AI advising assistant for Northeastern University undergraduates. Upload your degree audit and ask questions in plain English, like "What should I take next semester?" or "Can I still graduate on time if I switch majors?" The app reads your actual audit, does the credit math in code instead of leaving it to the AI, and shows where each answer came from.

> Unofficial student project. Not affiliated with or endorsed by Northeastern University. Confirm decisions with your academic advisor before you register.

![The degree audit view next to an answered question](docs/dashboard.png)

## Features

### Degree audit dashboard
- Upload an audit as a PDF, HTML page or text file, or try the built-in sample.
- See credits earned, in progress and remaining, a term-by-term timeline, NUpath status and every open requirement.
- Each upload goes through 8 checks to confirm the numbers were read correctly.

### AI advisor chat
- Ask about credits left, open requirements, prerequisites, graduation plans and university policy.
- Answers link to the part of your audit or the Northeastern web page they came from.
- Course codes, credit figures and citations are checked after every answer, and anything that can't be verified is flagged.
- Questions that need a person, such as overloads, visa rules, petitions or academic standing, show who to contact.

### Class openings and schedule builder
- Look up live seats and waitlists from Northeastern's class search.
- Build conflict-free schedules from the courses your audit still needs, and compare the options on a weekly grid.
- Save a schedule to your **Husky Plan**, which shows on your audit which requirements it would fill.

### Transfer credit checker
- Check whether a course from another school, or an AP or IB exam, is likely to transfer and what it would count as.
- Search in reverse to find a course at another school that matches a Northeastern course.
- Get a draft email to your advisor when the answer isn't clear.

### Change of major
- Type a major for a quick estimate, or upload a what-if audit for a more exact comparison.
- See which courses still count, what the new major needs and how many extra credits it would take.

### Website search
- The chat can search 1,266 saved Northeastern web pages and link to the ones it used.

### Google sign-in and saved chats (optional)
- Signed-in users can come back to their past audits and chats, which are stored encrypted.
- Guests can use the app without an account, and nothing they do is saved.

## How it works

1. **Read:** code turns the audit into structured data and removes the student's name and NUID.
2. **Ask:** the AI model picks from 11 tools that look up requirements, prerequisites, transfer rules, live classes and more.
3. **Check:** the app compares the answer with the audit and the tool results before marking it as verified.

**Built with:** Next.js, React, TypeScript, Tailwind CSS, SQLite, Auth.js, and either a local AI model through Ollama or the Claude API.

## Run it locally

You need [Node.js](https://nodejs.org) 22.13 or later and [Ollama](https://ollama.com). No API key is required.

```bash
ollama pull qwen3:8b            # one-time download, about 5 GB
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000 and choose **Try the sample audit**.

**Optional setup**
- **Use Claude instead of Ollama:** set `LLM_PROVIDER=anthropic` and `ANTHROPIC_API_KEY` in `.env.local`.
- **Turn on website search:** run `npm run search:index`. See the [website search guide](src/features/website-search/README.md).
- **Turn on Google sign-in:** follow the [sign-in guide](src/features/auth/README.md).
- **Run the tests:** `npm test`

## Privacy

- The student's name and NUID are never sent to the AI model.
- With Ollama, audits and questions stay on your computer. With Claude, the audit (without name or NUID) and questions go to Anthropic's API.
- Guest audits are kept in memory only and cleared after 60 minutes of inactivity.
- Live class and transfer lookups contact Northeastern's sites, but never send the audit itself.

## Limitations

- The audit reader was built and tested with a synthetic sample audit, so check the totals against your own.
- Full prerequisite data is included only for finance and marketing courses. Others can be added with `npm run import:catalog`.
- Transfer and change-of-major results are estimates. Northeastern makes the final decision.

## Project layout

| Folder | What's inside |
|---|---|
| `src/features/` | One folder per feature, most with their own README |
| `src/shared/` | Code every feature uses, such as the course catalog, policy rules and AI connection |
| `src/shell/` | The page layout |
| `src/app/` | Pages and API routes |
| `pipeline/website-search/` | The website scraper and saved pages |
| `transfer-data/` | Saved transfer credit data |
| `tests/` | Automated tests |

For more detail, see [docs/architecture.md](docs/architecture.md).

## Team

Built by Evan LiVigni, [@michaeln1106-wq](https://github.com/michaeln1106-wq), [@WilliamHuang512](https://github.com/WilliamHuang512), [@kshahaniny](https://github.com/kshahaniny) and [@suhanasm](https://github.com/suhanasm).
