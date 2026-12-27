# QuizVerse Exam Prep — GitHub + Meta Muse Daily Auto-Sync Guide

Repository: `https://github.com/rajamurad941/QUIZ-VERSE-DATA` (public repo)  
Live Feed URLs used by Android App (Zero APK updates needed!):
- Questions: `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/questions.json`
- Current Affairs: `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/current_affairs.json`
- Study Notes / Formulas: `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/notes.json`

Starter files are already ready in `c:\QUIZ\github_feed_starter\`.

Just like **Suvichar Poster Maker (`rajamurad941/SUVICHAR-APP`)**, **no paid AI API key is exposed inside the APK**.  
Meta Muse AI publishes verified daily exam questions to `questions.json` on GitHub once every day, and the Android app automatically syncs and caches them offline!

---

## Exact JSON Schema (`questions.json`)

```json
{
  "version": 1,
  "updatedAt": "2026-12-26",
  "questions": [
    {
      "id": "ca_en_20261226_1",
      "category": "current_affairs",
      "language": "English",
      "difficulty": "Medium",
      "question": "Question text here?",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "correctIndex": 0,
      "explanation": "Short exam-focused explanation with facts/articles/dates."
    }
  ]
}
```

### Supported `category` keys (exact lowercase)
- `upsc` — UPSC / Civil Services (Polity, History, Geography, Economy, Environment)
- `ssc` — SSC CGL / CHSL / MTS (Quant, Reasoning, GK, English)
- `banking` — IBPS / SBI / RBI Banking Awareness & Economy
- `railways` — RRB NTPC / Group D Science & Static GK
- `state_psc` — State PSC Exams (BPSC, UPPSC, MPSC, MPPSC, JPSC, RAS)
- `defence` — Police & Defence (Bihar/UP/Delhi Police, NDA, CDS, AFCAT, Agniveer)
- `current_affairs` — Daily National / International Current Affairs & Schemes

### Supported `language` values
- `English`, `Hindi`, `Marathi`, `Bengali`, `Tamil`, `Telugu`, `Gujarati`, `Kannada`, `Malayalam`, `Punjabi`

---

## Daily Prompt for Meta Muse AI

```text
# ROLE: EXPERT INDIAN GOVT EXAM QUESTION BANK ENGINE
App Name: QuizVerse Exam Prep
Target GitHub Repository: `rajamurad941/QUIZ-VERSE-DATA` (branch: `main`)
Target File: `questions.json`

Every day at 06:00 AM IST, append 18 to 24 fresh, factually verified Indian Government Competitive Exam MCQs (keeping existing recent questions, avoiding duplicate IDs):
- 3 questions each for `upsc`, `ssc`, `banking`, `railways`, `state_psc`, `current_affairs`
- Provide questions in `Hindi`, `English`, and `Marathi` (and rotate `Bengali`, `Tamil`, `Telugu`, `Gujarati`, `Kannada`, `Malayalam`, `Punjabi` on alternate days).
- Every question MUST include:
  - unique `id`
  - exact `category`
  - exact `language`
  - `difficulty` (`Easy`, `Medium`, `Hard`)
  - `question`
  - `options` (EXACTLY 4 choices)
  - `correctIndex` (0, 1, 2, or 3)
  - concise, exam-oriented `explanation` (include constitutional article, formula, year, or trick)
- Update `"updatedAt"` to today's YYYY-MM-DD date and commit cleanly to `main`.
```
