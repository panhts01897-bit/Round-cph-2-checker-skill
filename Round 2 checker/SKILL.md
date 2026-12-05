---
name: round-2-verify-construction-project-hunt
description: Verification workflow for the Round 2 deliverables of the Construction Project Hunt 2026 contest (the Round 2 Detailed Research Data Workbook .xlsx and the Round 2 Report Template .docx). Checks that the information is correct by cross-checking it on many sources, then checks the contest rules and the file structure. Use this skill whenever the user asks to check, verify, review, proofread, audit, fact-check or "make sure it is correct" for their Construction Project Hunt Round 2 workbook or report, before submitting, or asks whether their sources, ratings, A-B-C-D profiles or Additional City table are right, even if they don't say "verify" explicitly.
---

# Construction Project Hunt 2026 - Round 2 Verify

Checks a team's Round 2 workbook and Word report **before submission**, in three parts, in this order:

1. **Information:** is it true? Check every key fact on many sources.
2. **Rules:** does it follow the contest rules?
3. **Structure:** does it match the organizers' files?

Companion to `round-2-construction-project-hunt` (the research and writing skill). This skill **reports problems and suggests fixes. It does not silently rewrite the team's work.** Fix only what the user approves.

## Inputs

Ask for, and confirm are actually uploaded (never assume): the filled **workbook (.xlsx)**, required, and the filled **report (.docx)**, recommended.

**The real submission must be fully English.** Draft or example files may contain Vietnamese explanations. Treat any Vietnamese text left in the final files as an error, except original source titles, organisation names and URLs (give an English translation next to them).

## Part 1 - Check the information on many sources (do this first)

A clean-looking file can still be wrong. For every key fact, find out whether it is correct. **Never rely on one source, and never rely on the team's own Source Log alone.**

### 1.1 List the facts to check
Pull these from the workbook and report: project name, location, developer / owner, status and timeline (approval, start and completion dates), land area, GFA, floors and height, investment value, number of beds / units / users, decision numbers and dates, consultants and contractors, foundation and HVAC statements, and every "Not publicly identified".

### 1.2 Check each fact on at least two independent sources
Use `web_search` and `web_fetch`. Prefer, in this order:
1. **Primary:** government decisions and portals (city People's Committee, Council, Department of Planning and Architecture / Construction), the investor or project management board, official tender portals.
2. **Secondary:** established news outlets, ideally 2 different ones (not one article republished elsewhere).
3. **Other:** consultant or contractor sites, company announcements.

Open the team's cited URLs. Then **search for the fact independently**, using English and Vietnamese terms, and use the **latest dated** source. Look for each fact: is it confirmed, contradicted, or newer information available?

### 1.3 Decide the result for each fact
- **Confirmed:** two or more independent sources agree. Record which.
- **Single source:** only one source found. Say so; label it single-source and ask the team to corroborate.
- **Conflict:** sources disagree (different dates, numbers, names). **Do not silently pick one.** Report both with their dates and tell the team to resolve it from the primary document and note the conflict in the workbook.
- **Wrong:** a source contradicts the file. Give the correct value and the source.
- **Outdated:** a newer source changes the status or timeline.
- **Missed:** the file says "Not publicly identified" but a source has it. **Search again for every "Not publicly identified"**; this is the most common error.
- **Unverifiable:** a source cannot be opened (PDF blocked, login wall). Say exactly which, and ask a person to open it.

### 1.4 Check what the source actually says
For each cited source: does the page say what the row claims? Watch for numbers that were rounded or mixed up, a decision number with the wrong year, a news article quoted for an official figure, and "design brief" information presented as "final design". Never claim to have verified something you could not open.

### 1.5 Check that inference is honest
Anything not in a source (24/7 operation, cooling demand, foundation type) must be labelled Estimate or Inference with its basis. Foundation depth, type and soil conditions must never be assumed.

## Part 2 - Rules

Check each rule and report violations:

- No invented facts, numbers, stakeholders or links. Missing data is written exactly **"Not publicly identified"**, with what needs confirming and with whom.
- Every key finding has a Source ID and an access date (dd/mm/yyyy). Source IDs exist in the Source Log.
- Each finding has exactly one status: **Confirmed fact / Estimate / Inference / Not publicly identified**. Estimates and inferences have a stated basis. Mixed statuses should be split into separate rows.
- **Deep foundation = caissons around 10 m or deeper.** Nothing assumed without evidence.
- No sentence says TC feasibility or suitability is confirmed. No claim that MCR sells or offers thermal caissons itself.
- Ratings are **Promising / Unclear / Limiting** only, with evidence. Little evidence means **Unclear**. Foundation already built means Project Readiness is **Limiting**.
- Preliminary only: no engineering design, TC sizing, heat-load calculations, market-entry strategy, or extensive Additional City analysis.
- Fully English text; English number format (43,959 m², not 43.959 m²); currency and date given for investment values.
- Status and timeline sources are recent. Project status goes stale quickly.

## Part 3 - Structure

- **Workbook:** the 7 sheets present and not renamed; headers unchanged; one row per project in Project Overview (P01, P02...); Round 1 No. recorded; dropdown columns use the allowed values (Development status, Current stage Early/Mid/Late/Unclear, Stakeholder category, Technical Data status, Opportunity ratings, Additional City Yes/No/Unclear, Source type); 9 information areas per project in Technical Data; 4 dimensions plus an overall row per project in Opportunity Assessment; Source IDs S01, S02... unique with URL and access date.
- **Report:** organizers' headings kept (A, B, C, D, Additional City, Part III, Part IV, References); one complete A-B-C-D section per assigned project; no leftover placeholders (`[Enter ...]`, team name, members, city); Additional City table filled (preliminary mapping is required); no extra sections the template does not have (appendices etc.) unless the organizers allow it; References table matches the Source Log.
- **Consistency:** names, dates, numbers and Source IDs are identical in the workbook and the report, and the report adds no fact that is not in the workbook.

## Workflow

### Step 1: Read both files fully
Open every sheet of the workbook and every section and table of the report. Make a list of the key facts (Part 1.1), all Source IDs, and all ratings. No code is needed; read the cells and text directly.

### Step 2: Go through Parts 2 and 3 as a checklist
Check each rule and structure item above, one by one, and note every violation with its sheet and cell (or report section). Pay special attention to the mistakes that are easy to miss:
- A Source ID cited anywhere that is not in the Source Log, or a Source Log entry with no URL or no dd/mm/yyyy access date
- Dropdown columns with free text instead of the allowed values
- A status with two values in one cell (split it into separate rows)
- An estimate or inference with no basis, or a "Confirmed fact" with no source or only one source
- A rating with no evidence, or "Promising" on thin evidence
- Leftover placeholders such as `[Enter ...]`, team name, members, city
- Vietnamese text or Vietnamese number format (43.959) left in the final files
- Sentences that claim feasibility ("is suitable for TC")
- Extra sections that are not in the organizers' template
- A project supported by fewer than 3 sources, or with no official source

### Step 3: Do Part 1 on the web
Run the web checks from Part 1 for the key facts. Work project by project, fact by fact. Keep a list of: confirmed, single-source, conflict, wrong, outdated, missed, unverifiable.

### Step 4: Report back
A short, prioritised list:
1. **Must fix:** wrong facts, conflicts, rule and structure violations
2. **Should fix:** missed information, single-source facts, warnings
3. **Nice to have:** polish, info items

For each item: where it is (sheet and cell, or report section), what is wrong, the evidence (source name, date, link), and the suggested fix. Then a verdict: **Ready to submit / Ready after the listed fixes / Not ready**. See `references/example-findings.md` for a worked example.

### Step 5: Fix and re-check
If the user wants fixes applied, work on a copy, change only what was approved, add any new sources to the Source Log, and go through the checklist again until no errors remain. Say honestly what you could not check.

## Behaviour rules

- Be direct and brief. List problems; do not lecture.
- Never invent a source or fact to fill a gap. Recommend "Not publicly identified" plus a follow-up.
- Never raise a rating to make the report look better.
- A clean checklist is not proof that the research is correct. Part 1 is what catches wrong facts.
