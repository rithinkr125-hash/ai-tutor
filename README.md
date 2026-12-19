# AI Tutor - Personalized Learning

AI Tutor is a single-file, offline-first study app with adaptive quizzes, a built-in tutor with worked explanations, per-topic progress tracking and a clean responsive interface.

**Live demo:** https://rithinkr125-hash.github.io/ai-tutor/

> **Demo project - not a production service.**
> Accounts, chats and progress are stored only in your browser's `localStorage`, and passwords are merely encoded with `btoa` (not secure). Use the **Try demo account** button and do not enter real credentials.

![AI Tutor dashboard](screenshots/ai-tutor-dashboard-desktop.png)

## Features

- **Dashboard** - questions answered, accuracy ring, quizzes taken, XP level, weakest topic and a study recommendation. The demo account includes sample progress so the page is not empty.
- **Ask Tutor** - ask questions about Python, Data Structures, SQL & DBMS or AI, in four answer styles: Explain, Simple (ELI5), Deep dive and Exam answer. Chats are saved to History and can be downloaded as Markdown notes.
- **Quiz** - topic quizzes with instant explanations and keyboard shortcuts (`1`-`4` to answer, `Enter` for next).
- **Study Lab** - AI tools for quizzes, flashcards, study plans and summaries (requires the optional advanced-AI host; see limitations).
- **History** - search, reopen or delete past chats and continue a conversation.
- **Progress** - accuracy per topic, quiz history and a reset option.
- **Light / dark theme** - defaults to the system preference, with a manual toggle.
- **Responsive layout** - desktop sidebar and a compact mobile bottom navigation bar.

## Screenshots

| Quiz | Ask Tutor |
| --- | --- |
| ![Quiz question](screenshots/ai-tutor-quiz-question-desktop.png) | ![Ask Tutor answer](screenshots/ai-tutor-ask-tutor-desktop.png) |

| Study Lab | Progress |
| --- | --- |
| ![Study Lab](screenshots/ai-tutor-study-lab-desktop.png) | ![Progress](screenshots/ai-tutor-progress-desktop.png) |

| Login | Dashboard |
| --- | --- |
| ![Login](screenshots/ai-tutor-login-desktop.png) | ![Dashboard](screenshots/ai-tutor-dashboard-desktop.png) |

Mobile dashboard:

![AI Tutor mobile dashboard](screenshots/ai-tutor-dashboard-mobile.png)

## Run locally

There is no build step and there are no dependencies. Either open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

Click **Try demo account** to explore the app as the sample student (Demo Student).

## Tech stack

- Single self-contained `index.html` file (HTML + CSS + vanilla JavaScript)
- `localStorage` for accounts, chat history and quiz results
- Built-in offline tutor answer bank and quiz question bank
- Optional host-provided AI bridge (`window.claude`) when embedded in a compatible host
- No external scripts, fonts, trackers or network calls

## Project structure

```text
index.html          entire application (UI, styles and logic)
screenshots/        desktop and mobile screenshots
LICENSE             MIT license
```

## How the AI works

- **Offline mode** (the default, and what the GitHub Pages demo uses): Ask Tutor matches your question against a built-in knowledge base covering Python, Data Structures, SQL & DBMS and AI fundamentals. Quiz questions also come from a built-in question bank. No request leaves the browser.
- **Advanced AI mode**: when the page is embedded in a host that exposes a `window.claude` bridge, Ask Tutor sends the conversation to that host's model and Study Lab becomes available. On the plain GitHub Pages site there is no such host, so Study Lab shows a notice and the tutor stays in offline mode.

## Status and limitations

- Front-end demo only: no backend, real authentication or cloud sync.
- All data (including the Base64-obfuscated password and the seeded demo progress) lives in browser `localStorage` and is tied to one browser profile.
- The demo account ships with sample stats and quiz history so the dashboard is not empty; these are placeholder values.
- Advanced AI features require the optional host bridge described above.
- Built as a single HTML file for easy sharing and embedding.

## License

MIT - see [LICENSE](LICENSE).
