<p align="center"><img src="docs/logo.svg" width="96" alt="WeRegretToInformYou logo: an envelope with a badge"></p>

<h1 align="center">WeRegretToInformYou</h1>

<p align="center"><b>An AI career coach and job-application assistant that runs on your own computer.</b><br>
It finds jobs that fit you, writes a truthful CV and cover letter for each one, fills in the application form in your own browser, and shows you what actually gets answers.</p>

<p align="center">Built by <b>Thanos Paidoulias</b></p>

<p align="center"><i>Work in progress. The source code is private while the tool is in development; this page describes what it does and how it is built.</i></p>

![The Jobs screen: found jobs with an overall score, interest and chances, and the selected job beside the list](docs/jobs-dark.png)

<sub>All screenshots use invented jobs and companies.</sub>

## Why

Anyone who has looked for a job knows the email that starts "We regret to inform you". Most of the work behind each application is repetitive: finding the roles, rewriting the same CV, answering the same form questions in a thousand wordings. This tool does that work, so the person's time goes to the decisions only they can make.

## What it does

- **Finds jobs.** Searches job boards and company career pages on a schedule, removes duplicates, and reads each ad with an AI model.
- **Scores every job two ways.** *Your interest* (your goals, places, level, pay) and *your chances* (how well you match, and how likely that employer is to hire someone where you live). The list is ordered by both together.
- **Shows the fit, requirement by requirement.** What speaks for you, what is missing, and a way to correct the judgement when it is wrong.
- **Writes the documents.** A CV and cover letter tailored to the ad, in 15 layouts. Every generated CV is read back by machine, two ways, to check an applicant-tracking system will read it correctly.
- **Applies in your own browser.** A Chrome helper fills the form from your saved answers. You can apply at once, queue jobs for a daily batch, or only prepare the documents.
- **Tracks what happens.** Reads replies from your job mail and moves each application through its stages: applied, task, interview, offer, rejected.
- **Tells you what works.** Answer rates by source, match, kind of role and country, shown only where there are enough applications to mean something.
- **Coaches.** An AI career coach that remembers the whole conversation, updates your profile from what you tell it, and writes messages or letters on request.

| Your fit for one job | What gets answers |
|---|---|
| ![A job's fit: match, interest, chances, a radar chart and each requirement judged](docs/job.png) | ![Analytics: applications, answer rate, and rates by source, match, role and country](docs/analytics.png) |

![Applications by stage](docs/applications.png)

## Principles

- **Truth only.** Documents and form answers use only facts the person has confirmed. Nothing is invented.
- **Your data stays on your computer.** No app server. You bring your own AI key (Gemini, Claude or OpenAI), kept in the operating system's password store.
- **You stay in charge.** Every behaviour is a setting. It never solves robot checks, never disguises the browser, and never signs in with your Google or LinkedIn password.
- **Careful with your accounts.** Daily limits and pauses on every site, so nothing gets locked by retries.
- **Accessible.** Keyboard only, screen readers, light and dark, checked automatically on every screen.

## How it is built

| Part | Technology |
|---|---|
| Engine | Python 3.13, FastAPI, Pydantic, SQLite |
| Front end | React 18, TypeScript (strict), Vite, TanStack Query; types generated from the API's OpenAPI document |
| Browser helper | A Chrome extension (Manifest V3) that fills forms in the person's own browser |
| Documents | Typst templates for CVs and letters |
| AI | Layered model use: a cheap model for bulk reading, a stronger one for writing, with cost tracked per job |
| Security | Local-only API with session cookie, Host and Origin checks, and a strict Content-Security-Policy |

Size today: about 52,000 lines of Python, 20,000 of TypeScript and 5,000 of extension JavaScript, with about 26,000 lines of tests.

**Quality gates on every change:** lint, formatting, type checks (Python and TypeScript), about 1,300 unit tests, about 100 front-end tests, about 95 tests that drive the Chrome helper against real pages, and end-to-end tests of every screen in a real browser with an accessibility checker.

## How it was made

I designed the product, set its rules and reviewed every change. The implementation was written with an AI coding agent (Claude Code), working in small steps that each had to pass the full set of checks before being merged. The project is as much an exercise in directing AI to build reliable software as it is a job-search tool.

## Status

Started in December 2026 and in daily use by its author. Not yet released; a public version is planned.
