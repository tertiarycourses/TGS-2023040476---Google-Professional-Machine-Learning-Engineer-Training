# Courseware QA Report — v8.0

**Course:** Google Professional Machine Learning Engineer Training  
**Course code:** TGS-2023040476  
**Release date:** 12 September 2026  
**Overall verdict:** PASS

## A. PowerPoint mandatory checklist — PASS

- Separate general trainer template and named Dr Alfred Ang profile slides are present.
- The learner material download process is shown as a four-stage visual flow.
- Assessment flow diagrams show WA-SAQ, Practical Performance, submission, feedback and sign-off.
- The certification-preparation slide links to `https://exams.tertiaryinfotech.com/` without inventing an unverified exam route.
- The cover shows one version only: v8.0; the filename carries the same version.
- Assessment candidates and answer keys all have the correct instrument-specific WSQ cover.
- Final render: 415/415 pages decoded; 49 editable native charts; four placed images including three generated visuals; zero off-canvas shapes; zero procedural click paths; zero `GENERAL` inventory anchors.

Fresh-eye visual QA inspected all 415 pages in overview sheets and 80 representative slides at 150–180 dpi. Two defects were found, fixed and rerendered: obscured assessment-flow labels on slide 413 and a K5 text overflow on slide 9.

## B. Assessment mandatory checklist — PASS

- Original instrument, count and timing preserved: 9-question open-ended WA-SAQ (60 minutes) and three-task Practical Performance (60 minutes).
- WA covers K1–K9; PP covers A1–A5; candidate and answer-key codes match.
- Candidate page order is cover, instructions/trainee information/grading, then questions or scenario.
- All four assessment PDFs passed the structural verifier; model-answer tables remain within page bounds.
- Candidate papers are learner-facing; answer keys are excluded from public GitHub and learner-facing Drive publication.

| Criterion | Assessment evidence | Activity / slide evidence |
|---|---|---|
| K1 | WA Question 1 | Activity 02; Domain 1 slides 19–83 |
| K2 | WA Question 2 | Activities 02 and 16; Domains 1 and 6 |
| K3 | WA Question 3 | Activities 14–15; Domain 5 slides 279–343 |
| K4 | WA Question 4 | Activities 12–13 and 16; Domains 4 and 6 |
| K5 | WA Question 5 | Activities 11, 14 and 15; Domains 2 and 5 |
| K6 | WA Question 6 | Activity 15; Domain 5 slides 279–343 |
| K7 | WA Question 7 | Runnable Python/configuration evidence across Activities 02–16 |
| K8 | WA Question 8 | Activities 03, 06 and 11; Domains 1 and 2 |
| K9 | WA Question 9 | Activities 01–02, 08, 13 and 14; platform decision coverage across all domains |
| A1, A2 | PP Task 1 | Activities 02–05; Domain 1 slides 19–83 |
| A3, A5 | PP Task 2 | Activities 06–15; Domains 2–5 slides 84–343 |
| A4 | PP Task 3 | Activities 12, 15 and 16; Domains 4–6 slides 214–408 |

## C. Lesson Plan — PASS

- Correct WSQ cover and v7.0/v8.0 version-control history.
- Four days total 32 hours: 30 training hours plus two assessment hours.
- Day totals and current slide ranges match the 415-slide deck.
- Six-page PDF inspected; table contrast, wrapping, footer and assessment rows are readable.

## D. Learner Guide — PASS

- Correct WSQ cover, version-control history, Arial body styling and footer.
- 159-page final PDF with detailed procedures for all 16 Activities, including Google Account, Console, project, billing, budget, IAM, API and Cloud Shell setup.
- Static TOC was checked against physical starts: learning outcomes p.6, D2 p.20, Activities p.81, source register p.158 and assessment summary p.159.
- Markdown source, DOCX and PDF were regenerated together after the final Activity-heading fixes.

## E. Activities and alignment — PASS

- Exactly 16 `activity-*` folders; each has a detailed `README.md` and same-basename `README.pdf`.
- All 55 named mock-data, script and configuration deliverables are present.
- Python sources compile. Thirteen representative execution paths were exercised, including canary promote/rollback, passing/failing release gates and model-monitoring output.
- The Activity 11 parity-checker defect discovered by executable QA was corrected in the generator and rerun successfully.
- Learner-facing files use “Activity,” not “Lab.”

## F. Files, versions and distribution — PASS

- One live v8.0 set in `courseware/`: PPTX/PDF, LG DOCX/PDF and LP DOCX/PDF.
- Office ZIP integrity and expected PDF page counts pass.
- Secret-pattern scan found no private keys, API keys, client secrets or bearer tokens.
- `assessment/`, `reference/`, `qa/`, `.env` and build tooling are excluded from learner-facing GitHub publication.
- Drive and LMS-TMS publication require separate external readback recorded after this local QA gate.
