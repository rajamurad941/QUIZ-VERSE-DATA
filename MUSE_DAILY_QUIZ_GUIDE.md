# QuizVerse Exam Prep — GitHub + Meta Muse Daily Auto-Sync Guide (v2)

Repository: `https://github.com/rajamurad941/QUIZ-VERSE-DATA` (branch: `main`)

Live Raw Feed URLs used automatically by the Android app (zero APK updates needed!):
- **MCQs:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/questions.json`
- **Current Affairs:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/current_affairs.json`
- **Study Notes & Formulas:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/notes.json`

---

## Exact JSON Schemas (Strict — Do NOT Change Field Names!)

### 1. `questions.json`
- Allowed `category` values (exact lowercase): `upsc`, `ssc`, `banking`, `railways`, `state_psc`, `defence`, `current_affairs`
- Allowed `difficulty` values (rotate evenly!): `Easy`, `Medium`, `Hard`
- Allowed `language` values: `Hindi`, `English`, `Marathi` (primary), plus optional rotation of `Bengali`, `Tamil`, `Telugu`, `Gujarati`, `Kannada`, `Malayalam`, `Punjabi`
- `options`: EXACTLY 4 distinct choices
- `correctIndex`: 0-based integer (`0`=A, `1`=B, `2`=C, `3`=D)

```json
{
  "version": 1,
  "updatedAt": "2026-12-27",
  "questions": [
    {
      "id": "ssc_hi_20261227_1",
      "category": "ssc",
      "language": "Hindi",
      "difficulty": "Medium",
      "examTag": "SSC CGL / CHSL",
      "question": "Objective question text only?",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "correctIndex": 0,
      "explanation": "Clear exam-focused explanation with article/date/formula/source."
    }
  ]
}
```

### 2. `current_affairs.json`
- Allowed `category` values (MUST match app filter chips!): `National`, `Economy`, `Science`, `Schemes`, `Sports`
- Array key MUST be `"items"` (NOT `"questions"` or `"news"`).

```json
{
  "version": 1,
  "updatedAt": "2026-12-27",
  "items": [
    {
      "id": "ca_20261227_1",
      "title": "Short factual headline",
      "summary": "2-3 sentence exam-relevant summary.",
      "category": "Science",
      "eventDate": "2026-12-27",
      "source": "PIB India / ISRO / RBI",
      "language": "Hindi",
      "examTip": "Which exam asks this and key fact to memorize."
    }
  ]
}
```

### 3. `notes.json`
- Array key MUST be `"notes"`.
- Allowed `type` values: `One-Liner`, `Formula`, `Trick`, `Short Note`

```json
{
  "version": 1,
  "updatedAt": "2026-12-27",
  "notes": [
    {
      "id": "note_20261227_1",
      "title": "Short note title",
      "subject": "Polity",
      "type": "One-Liner",
      "language": "Hindi",
      "content": "• Fact 1\n• Fact 2\n• Fact 3"
    }
  ]
}
```

---

## Bulletproof Daily Copy-Paste Prompt for Meta Muse AI

```text
You are the Daily Exam Prep Content Engine for my 100% free Android app "QuizVerse Exam Prep".

Target GitHub Repository: https://github.com/rajamurad941/QUIZ-VERSE-DATA (branch: main)
First read `MUSE_DAILY_QUIZ_GUIDE.md` in that repo and strictly follow all field names, exact enum values, and JSON schemas.

Schedule: Run EVERY DAY at 06:00 AM IST.

CRITICAL SAFETY & QUALITY RULES:
- Objective MCQs ONLY (4 distinct options). NEVER add subjective/essay questions.
- NEVER copy text from copyrighted coaching institutes, Telegram PDFs, or NCERT PDFs. Write 100% original exam-style questions verified against official public facts (PIB India, RBI, ISRO, ECI, official exam syllabi).
- NEVER delete or overwrite existing entries — ALWAYS preserve old entries (append new items to `questions.json` & `notes.json`, and prepend new items to `current_affairs.json` so latest news stays on top).
- Check existing IDs and question text so ZERO duplicate IDs or duplicate questions are ever added.
- Verify every single `correctIndex` (0 = first option, 1 = second, 2 = third, 3 = fourth) against the explanation. If unsure about a fact, DO NOT include that question.
- Write pure valid UTF-8 JSON (NO markdown ```json fences, NO trailing commas, NO comments).

DAILY OUTPUT:
1. `questions.json`: Append 21 fresh verified MCQs (3 per category: `upsc`, `ssc`, `banking`, `railways`, `state_psc`, `defence`, `current_affairs`).
   - Mix `difficulty` evenly across `Easy`, `Medium`, and `Hard` (1 Easy, 1 Medium, 1 Hard per category daily).
   - Languages: Include `Hindi`, `English`, and `Marathi` every day (and rotate `Bengali`, `Tamil`, `Telugu`, `Gujarati`, `Kannada`, `Malayalam`, `Punjabi` on alternate days).
   - Include accurate `examTag` (e.g., `UPSC Prelims`, `SSC CGL`, `IBPS PO`, `RRB NTPC`, `BPSC / UPPSC`, `Police / NDA`, `Daily CA`).
   - Include concise exam-oriented `explanation` (why the answer is right + key article/formula/year/source).
   - Update `"updatedAt"` to today's YYYY-MM-DD date.
2. `current_affairs.json`: Prepend 3–5 verified daily news summaries to `"items"` using ONLY categories: `National`, `Economy`, `Science`, `Schemes`, `Sports`. Include `eventDate`, `source` (PIB/RBI/ISRO/ECI/major news), `examTip`, and `language` (`Hindi` or `English`). Update `"updatedAt"`.
3. `notes.json`: Append 1 high-yield study note (`One-Liner`, `Formula`, `Trick`, or `Short Note`) covering Polity Articles, History dates, Geography, Maths shortcuts, Reasoning tricks, Science SI units, or Banking terms. Update `"updatedAt"`.
4. Validate all 3 JSON files parse cleanly with zero syntax errors, then commit them to `main` with message `Daily update YYYY-MM-DD`.
```
