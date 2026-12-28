# PL-300 Study Coach

A free study app for Microsoft's **PL-300 Power BI Data Analyst** exam.
**Try it:** https://thuytrinht4.github.io/pl300-coach/

![PL-300 Study Coach: the Today view](screenshot.png)

## What it does
- **244 original practice questions** covering the 4 exam areas (Prepare, Model, Visualize, Manage) and 17 study topics.
  Every option comes with an explanation of why it is right or wrong.
- **Today:** a daily set that mixes reviews that are due with new questions, weighted towards your weakest topics.
- **Spaced repetition** (SM-2, like Anki): missed questions come back the next day, and known ones after longer and
  longer gaps. "Active recall" mode hides the options until you've thought of an answer.
- **Mock exams:** timed 25- or 50-question exams weighted like the real exam (27/27/27/19 %), with a review afterwards.
- **Progress:** streak, a 16-week activity heatmap, and mastery and accuracy by topic.
- **Free accounts** (email or Google): your progress is saved online and follows you to any device. Without an account,
  it's kept in your browser.

## How it's built
| Part | Choice | Why |
|---|---|---|
| Front end | One HTML file, plain JavaScript, no framework | Fast to load, nothing to update or patch |
| Hosting | GitHub Pages | Free; publishing is a `git push` |
| Sign-in | Firebase Authentication (email/password + Google) | Free plan, no server to run |
| Database | Cloud Firestore, one folder of documents per user | Free plan, and it never pauses |
| Data security | [`firestore.rules`](firestore.rules) | Each signed-in user can read and write only `users/<their id>/…` |

**Data model** (per user, `users/<uid>/docs/`):

| Document | Contents |
|---|---|
| `profile` | first and last visit, number of sessions |
| `srs` | the spaced-repetition state of every question seen: repetitions, ease, interval, due date, lapses |
| `day-YYYY-MM-DD` | one log per study day: sessions, and every answer with the time taken |
| `exam-<id>` | one per mock exam: score and results by area and by topic |

The browser keeps a local copy of every document, so studying never waits for the network. When someone signs in,
anything they did as a guest is merged into their account. Day logs and exams are combined, and for each question the
most recent answer wins.

## Disclaimer
Not affiliated with or endorsed by Microsoft. PL-300 and Power BI are Microsoft trademarks. The questions are original
practice questions written for this app, not real exam questions.
