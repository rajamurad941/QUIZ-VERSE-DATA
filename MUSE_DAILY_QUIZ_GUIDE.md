# QuizVerse Exam Prep — Daily Verified Content Guide (v3)

Repository: `https://github.com/rajamurad941/QUIZ-VERSE-DATA` (branch: `main`)
App compatibility: build 1.1.3 supports the full v3 schema below (region/state/sourceUrl/verified, all categories, state-wise filters, World/India tabs). Older build 1.1.2 safely ignores extra fields.

Live Raw Feed URLs used automatically by the Android app (zero APK updates needed!):
- **MCQs:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/questions.json`
- **Current Affairs:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/current_affairs.json`
- **Study Notes & Formulas:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/notes.json`

Schedule: every day at 06:00 AM IST. Publishing uses the repo deploy key (`Jadugar QuizVerse Publisher`, write access) over the SSH-over-HTTPS tunnel; commit only the data files (plus this guide when it changes) by explicit path, never force-push.

---

## Strict verification (no fake news / no rumors)

- Verify every item against official or reliable primary sources BEFORE publishing:
  - India: PIB India (pib.gov.in), RBI, ISRO, MEA, NITI Aayog, Parliament / Supreme Court, Election Commission, government ministries, DRDO / armed forces.
  - World: UN, WHO, IMF, World Bank, WTO, UNESCO, official summit/government releases, Reuters/AP-verified facts.
  - States & UTs: state information departments (e.g. Bihar IPRD, UP Information Dept, Maharashtra DGIPR) and PIB state releases; otherwise credible national news confirmed by at least 2 sources.
- Double-check every date, number, rank, amount, scheme name, appointment, award winner, and state name.
- Skip unverified rumors, gossip, political opinions, and local crime with zero exam relevance.
- Set `"verified": true` only after double-checking, and ALWAYS include `"source"` and a real `"sourceUrl"` that was actually opened — never fabricate a URL.
- Write 100% original wording. Never copy text from coaching institutes, Telegram PDFs, or NCERT PDFs.
- If enough verified items cannot be found to hit the daily range, publish what is verified and report the shortfall plainly — never pad with unverified items.

## Daily volume (full coverage)

1. `current_affairs.json` — **~25–40 verified items/day**, prepended newest-first:
   - `"region": "India"` ~10–15 (national, economy/RBI, schemes, defence, science & tech, polity, appointments, awards, sports, environment, important days)
   - `"region": "World"` ~5–8 (UN/WHO/IMF/World Bank, summits, agreements, global economy/science/sports)
   - `"region": "State"` — Bihar 3–5 plus 8–12 across other states/UTs where exam-relevant verified news occurred
   - Languages: Hindi AND English every day, plus Marathi where possible.
   - Retention: keep at least the last 45+ days (Weekly Mega Quiz & Monthly Digest). Never delete recent history; deduplicate by `id` or normalized `title` + `eventDate`.
2. `questions.json` — **~35–40 fresh objective MCQs/day**, appended (never wipe earlier questions):
   - 15–20 `"category": "current_affairs"` converted from the day's major verified World/India/Bihar/State news
   - 3 each for `ssc`, `railways`, `upsc`, `banking`, `state_psc`, `defence`
   - ~70% Hindi + English, ~30% Marathi & other Indian languages; mix Easy/Medium/Hard.
3. `notes.json` — **1–2 study notes/day**, appended (Polity Articles, Maths/Reasoning tricks, Science formulas/SI units, RBI/Banking terms, Bihar/State static GK, Hindi/English grammar, History dates, Geography).

Update `"updatedAt"` to today's `YYYY-MM-DD` (IST) in all three files. Validate all three files as pure UTF-8 JSON (no fences, trailing commas, or comments), zero duplicate IDs, before pushing.
Commit message: `Daily verified update YYYY-MM-DD (Full World + India + States)`.

---

## Exact JSON schemas (strict — do NOT change field names!)

### 1. `current_affairs.json`
- Array key MUST be `"items"`.
- Allowed `category` values (exact): `National`, `International`, `Economy`, `Schemes`, `Science`, `Sports`, `Awards`, `Appointments`, `Defence`, `Environment`
- Allowed `region` values (exact): `India`, `State`, `World`
- `state`: exact English state/UT name when `region` is `State` (e.g. `Bihar`, `Uttar Pradesh`, `Maharashtra`, `Jammu and Kashmir`, `Ladakh`), else empty string `""`.
- Allowed `language` values: `Hindi`, `English`, `Marathi`
- Legacy items published before v3 may lack `region`/`state`/`sourceUrl`/`verified`; leave them untouched. Every NEW item must carry all fields below.

```json
{
  "version": 1,
  "updatedAt": "2026-12-29",
  "items": [
    {
      "id": "ca_20261229_6",
      "title": "Clear factual headline",
      "summary": "2–3 crisp factual sentences with verified dates, numbers, and names.",
      "category": "National",
      "region": "India",
      "state": "",
      "eventDate": "2026-12-28",
      "source": "PIB India",
      "sourceUrl": "https://pib.gov.in/...",
      "language": "English",
      "examTip": "One-line takeaway for UPSC / SSC / BPSC / RRB / Banking / Police.",
      "verified": true
    }
  ]
}
```

### 2. `questions.json`
- Allowed `category` values (exact lowercase): `upsc`, `ssc`, `banking`, `railways`, `state_psc`, `defence`, `current_affairs`
- Allowed `difficulty` values: `Easy`, `Medium`, `Hard`
- Allowed `language` values: `Hindi`, `English`, `Marathi` (primary), plus rotation of `Bengali`, `Tamil`, `Telugu`, `Gujarati`, `Kannada`, `Malayalam`, `Punjabi`
- `options`: EXACTLY 4 distinct choices. Objective MCQs only, never subjective/essay.
- `correctIndex`: 0-based integer (`0`=first, `1`=second, `2`=third, `3`=fourth); verify it strictly matches the `explanation`. If unsure about a fact, do not include that question.
- `id`: unique with date, e.g. `ca_hi_20261229_2`, `ssc_en_20261229_1`.
- `examTag`: e.g. `Bihar CA / BPSC`, `World CA`, `India CA`, `SSC CGL`, `UPSC Prelims`, `RRB NTPC`, `IBPS PO`, `Police / NDA`.

```json
{
  "version": 1,
  "updatedAt": "2026-12-29",
  "questions": [
    {
      "id": "ca_en_20261229_2",
      "category": "current_affairs",
      "language": "English",
      "difficulty": "Medium",
      "examTag": "India CA",
      "question": "Objective question text only?",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "correctIndex": 0,
      "explanation": "Clear exam-focused explanation naming the correct answer, with article/date/formula/source."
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
  "updatedAt": "2026-12-29",
  "notes": [
    {
      "id": "note_20261229_2",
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

## Pre-push checklist

- All three JSON files parse as UTF-8; exact field sets and enum values on every new entry.
- Zero duplicate IDs; no duplicate normalized CA titles (+eventDate) or question facts vs all existing entries (a translation of an existing question is a duplicate).
- Old entries preserved exactly and in original relative order; CA newest-first, questions/notes appended.
- Totals reconcile: previous totals + today's additions; `updatedAt` = today (IST).
- After pushing, verify the three live raw feeds: parse, totals, new IDs present, `updatedAt` correct.
