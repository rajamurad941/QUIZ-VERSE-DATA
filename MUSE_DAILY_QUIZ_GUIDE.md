# QuizVerse Exam Prep — Daily Verified Content Guide (v4)

Repository: `https://github.com/rajamurad941/QUIZ-VERSE-DATA` (branch: `main`)
App compatibility: build 1.1.3 supports the v3 daily schema and v4 subject banks below (region/state/sourceUrl/verified, all categories, state-wise filters, World/India tabs). Older build 1.1.2 safely ignores extra fields.

Live Raw Feed URLs used automatically by the Android app (zero APK updates needed!):
- **MCQs:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/questions.json`
- **Current Affairs:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/current_affairs.json`
- **Study Notes & Formulas:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/notes.json`
- **Subject Banks:** `https://raw.githubusercontent.com/rajamurad941/QUIZ-VERSE-DATA/main/banks/bank_<subjectId>.json`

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
   - Bilingual Hindi + English only (v4 locked 2026-12-29, supersedes the earlier ~70/30 language mix); mix Easy/Medium/Hard.
3. `banks/bank_<subjectId>.json` — **20–30 official-syllabus MCQs/day** across 2–3 chapters, bilingual Hindi (`hi`) + English (`en`), append-only (see v4 banks section below).
4. `notes.json` — **1–2 study notes/day**, appended (Polity Articles, Maths/Reasoning tricks, Science formulas/SI units, RBI/Banking terms, Bihar/State static GK, Hindi/English grammar, History dates, Geography).

Update `"updatedAt"` to today's `YYYY-MM-DD` (IST) in every file touched. Validate all files as pure UTF-8 JSON (no fences, trailing commas, or comments), zero duplicate IDs, before pushing.
Commit message: `Daily verified update YYYY-MM-DD (Full World + India + States)` (banks-only commits may add `(Official Syllabus Banks v4)`).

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
- Allowed `language` values for NEW questions: `Hindi`, `English` only (bilingual, v4). Legacy questions in other languages stay untouched.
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

## v4: Subject-wise official-syllabus banks (`banks/bank_<subjectId>.json`)

### Strict rules (non-negotiable)
- NO PDF copying, NO NCERT/coaching text copying, NO vague "NCERT concepts".
- Only 100% ORIGINAL objective MCQs based on OFFICIAL EXAM NOTIFICATION syllabus chapters and the prescribed difficulty level (`10th` / `12th` / `Graduation` / `Technical/PG`), bilingual Hindi (`hi`, Devanagari) + English (`en`).
- Every MCQ: exactly 4 distinct options, 1 unambiguously right answer (`correctIndex` 0–3, verified against the explanation, correct position varied), crisp verified explanation, `sourceType` (`Official Syllabus Original MCQ` or `Official PYQ Pattern`), `sourceRef` (official commission/syllabus chapter + year where known, e.g. `BPSC CCE Official Syllabus - Polity Art.12-51A`), `verified: true`. Never push duplicate (a translation of the same fact is a duplicate) or unverified/ambiguous questions.
- No fake merged jobs: SDM/SDO = `bpsc_cce` (NOT `bpsc_ae`; `bpsc_ae` is only Assistant Engineer Civil/Mech/Elec); `bssc_inter` (12th) and `bssc_cgl` (Graduation) are separate (`bssc_inter_cgl` is banned); `uppsc_pcs` and `uppsc_ro_aro` are separate; `maha_tet` is teacher-only; `bihar_stet` is teacher-eligibility only. Telangana = TGPSC (`tgpsc.gov.in`, examId `tspsc_group` for compatibility); Rajasthan RSSB = `rssb.rajasthan.gov.in`; BPSC = `bpsc.bihar.gov.in`.
- Tag `examIds` only where the chapter/level genuinely fits that exam's official syllabus.
- Daily banks target: pick 2–3 chapters, append 20–30 MCQs. Rotation priority: `polity`, `history`, `bihar_gk`, `up_gk`, `science`, `maths`, `physics_grad`, `maths_grad`, `engineering`, `banking_awareness`, `pedagogy`, then the remaining subjects/state GK.
- Append-only: never delete or edit existing bank questions; continue the ID sequence per chapter+language.
- Optional `exams_catalog.json`: update only when a state/UT's latest official notification marking rule or syllabus changes, verified from the official URL only.

### Valid `subjectId` values
- Core: `polity`, `history`, `geography`, `economy`, `science`, `physics_grad`, `maths`, `maths_grad`, `reasoning`, `english`, `hindi`, `computer`, `banking_awareness`, `current_affairs`, `engineering`, `pedagogy`
- State GK: `bihar_gk`, `up_gk`, `state_gk_jharkhand`, `state_gk_madhya_pradesh`, `state_gk_rajasthan`, `state_gk_maharashtra`, `state_gk_west_bengal`, `state_gk_delhi`, `state_gk_gujarat`, `state_gk_haryana`, `state_gk_punjab`, `state_gk_uttarakhand`, `state_gk_himachal_pradesh`, `state_gk_chhattisgarh`, `state_gk_tamil_nadu`, `state_gk_telangana`, `state_gk_andhra_pradesh`, `state_gk_karnataka`, `state_gk_kerala`, `state_gk_odisha`, `state_gk_assam`, `state_gk_arunachal_pradesh`, `state_gk_jammu_and_kashmir` (etc. for all 36 States/UTs)

### Valid `chapterId` values (exact match required)
- polity: `pol_making`, `pol_fr_dpsp`, `pol_union`, `pol_judiciary`, `pol_panchayat`, `pol_state`
- history: `his_ancient`, `his_medieval`, `his_modern`, `his_culture`
- geography: `geo_phys`, `geo_india`, `geo_env`
- economy: `eco_macro`, `eco_budget`, `eco_bank`
- science: `sci_phy`, `sci_chem`, `sci_bio`
- physics_grad: `sci_g_mech`, `sci_g_em`, `sci_g_chem`, `sci_g_bio`
- maths / maths_grad: `mth_arith`, `mth_comm`, `mth_adv`, `mth_high` (grad only)
- reasoning: `rsn_verbal`, `rsn_logic`, `rsn_puzzle`
- english: `eng_gram`, `eng_vocab`, `eng_rc`
- hindi: `hin_vyak`, `hin_shabd`, `hin_sah`
- computer: `cmp_basics`, `cmp_net`
- banking_awareness: `bnk_rbi`, `bnk_terms`, `bnk_org`
- current_affairs: `ca_india`, `ca_world`, `ca_static`
- engineering: `eng_maths`, `eng_mech`, `eng_civil`, `eng_elec`, `eng_thermo`
- pedagogy: `ped_cdp`, `ped_meth`
- State GK (`<stateId>` = the subjectId): `<stateId>_his`, `<stateId>_geo`, `<stateId>_pol` (e.g. `bihar_gk_his`, `up_gk_geo`)

### Exact verified `examIds`
- Central: `ssc_cgl`, `ssc_gd`, `rrb_ntpc`, `upsc_cse`, `rrb_group_d`, `ssc_chsl`, `ssc_mts`, `upsc_nda`, `upsc_cds`, `ibps_po`, `sbi_po`, `ibps_clerk`, `rrb_alp`, `rpf_si_constable`, `ssc_cpo`, `ssc_steno`, `rbi_grade_b`, `agniveer`, `afcat`, `upsc_capf`, `upsc_epfo`, `ctet`, `kvs_nvs`, `ugc_net`, `cuet_ug`
- Bihar: `bihar_daroga`, `bpsc_cce`, `bpsc_tre`, `bihar_police`, `bpsc_ae`, `bssc_inter`, `bssc_cgl`, `bihar_stet`
- UP: `up_police_constable`, `up_police_si`, `uppsc_pcs`, `uppsc_ro_aro`, `upsssc_pet`, `uptet_supertet`, `uppsc_ae`
- Other major states/UTs: `jpsc_cce`, `jssc_cgl`, `jtet`, `mppsc_pcs`, `mp_police`, `mp_tet`, `rpsc_ras`, `raj_police_patwari`, `reet`, `mpsc_rajyaseva`, `maha_police`, `maha_tet`, `wbcs`, `wb_police_food`, `delhi_police`, `dsssb`, `gpsc_class12`, `guj_police_talati`, `hpsc_hcs`, `ppsc_punjab`, `ukpsc_uksssc`, `hppsc_hp`, `cgpsc_vyapam`, `tnpsc_group`, `tspsc_group`, `appsc_group`, `kpsc_kas`, `kerala_psc`, `opsc_ossc`, `apsc_assam`, `arunachal_appsc`, `jkpsc_jkssb`, `goa_psc`, `manipur_psc`, `meghalaya_psc`, `mizoram_psc`, `nagaland_npsc`, `sikkim_spsc`, `tripura_tpsc`, `ladakh_ssrb`, `chandigarh_admin`, `puducherry_psc`, `andaman_nicobar`, `dnh_dd`, `lakshadweep`

### Bank file schema (exact field set, no extras)
- `id`: `<chapterId>_<hi|en>_<3-digit seq>`, e.g. `pol_fr_dpsp_en_001`; unique across all banks.
- `category`: one of `upsc`, `ssc`, `banking`, `railways`, `state_psc`, `defence`, `current_affairs` (best fit).
- `difficulty`: `Easy` | `Medium` | `Hard`; `language`: `hi` | `en`; `level`: `10th` | `12th` | `Graduation` | `Technical/PG`.

```json
{
  "version": 1,
  "subjectId": "polity",
  "updatedAt": "2026-12-29",
  "questions": [
    {
      "id": "pol_fr_dpsp_en_001",
      "question": "Objective question text only?",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "correctIndex": 1,
      "explanation": "Double-checked crisp explanation naming the correct answer.",
      "category": "upsc",
      "difficulty": "Medium",
      "language": "en",
      "examTag": "GRADUATION • Fundamental Rights",
      "examIds": ["upsc_cse", "bpsc_cce", "uppsc_pcs", "ssc_cgl"],
      "subjectId": "polity",
      "chapterId": "pol_fr_dpsp",
      "topic": "Fundamental Rights & Writs",
      "level": "Graduation",
      "sourceType": "Official Syllabus Original MCQ",
      "sourceRef": "UPSC/BPSC Official Polity Syllabus - Articles 12-35",
      "verified": true
    }
  ]
}
```

---

## Pre-push checklist

- All JSON files touched parse as UTF-8; exact field sets and enum values on every new entry (bank `chapterId`/`examIds` must match the v4 lists exactly).
- Zero duplicate IDs; no duplicate normalized CA titles (+eventDate) or question facts vs all existing entries (a translation of an existing question is a duplicate).
- Old entries preserved exactly and in original relative order; CA newest-first, questions/notes appended.
- Totals reconcile: previous totals + today's additions; `updatedAt` = today (IST).
- After pushing, verify the live raw feeds touched (daily files and/or bank files): parse, totals, new IDs present, `updatedAt` correct.
