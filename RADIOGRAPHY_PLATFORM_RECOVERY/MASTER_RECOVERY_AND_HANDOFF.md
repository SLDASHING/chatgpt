# RADIOGRAPHY STUDY PLATFORM — MASTER RECOVERY AND NEXT-CHAT HANDOFF
Updated: 2026-12-15. Canonical repository: https://github.com/SLDASHING/chatgpt (main). GitHub Pages: https://sldashing.github.io/chatgpt/

## Owner's enduring objective
Develop a single, continuously growing program-wide RAD / Radiography learning platform covering ALL radiography university courses (not only Patient Care), including future positioning, anatomy, radiation physics, radiation protection, image production, pathology, procedures and clinical courses as materials arrive, and eventually a cumulative board-preparation examination. Existing independent examination modules must remain operational, with separate course/category selection, independent settings, chapter/topic selectors, color-coded comprehensive study guides, question banks, practice and exam simulation, grading, feedback, review of every missed question and missed-only retakes. No new materials should overwrite existing exams. Future course content should be appended as separate modules or datasets and surfaced in one central dashboard.

## Existing published pages
- Patient Care Final: patient-care-final-exam.html — 396 question records at last code inspection, 16 chapter study guide, Jeopardy review, exam setup, missed-only retake, color-coded guide and detailed feedback presentation.
- Patient Care Chapters 11,20,21: patient-care-chapters-11-20-21.html
- Patient Care Chapters 14,15: patient-care-chapters-14-15.html
- RAD 130 Spine & Skull positioning final: rad130-positioning-final-exam.html — previously shown as 276 questions; source review, CR angles, obliques, Scotty dog, skull, face, sinus, SI joints. Count is historical, verify source before asserting current.
- Other existing files: inventory repository before editing; never overwrite index.html or existing exams without explicit approval.

## Latest patient-care changes
- Guide visual organization: commit b00c797172a39a3de92e3618b56ab1650689b97f — all 16 chapter study guide panels, color coding, navigation, definition cards.
- Feedback expansion: commit adab4cb0a40f5b862d89bfd2326871c03671b5a6 — chapter term definitions, option comparisons, chapter context, clinical application. Caveat: generic source rationales remain and require content-by-content review.
- Oxygen question R036 in Chapter 17: commit d3b8c15af25635fe1d8e3d337e06afa5911e9eeb — revised misleading EXCEPT item to unambiguous authorized-order/PRN question. Original course wording and key preserved below. The original was 'All the following statements regarding oxygen delivery are true EXCEPT' with options: (A) 'oxygen is clssified as a drug and must be prescibed by a pysician'; (B) 'the rate of delivery and mode of delivery must be part of a physician order for oxygen'; (C) 'oxygen may be ordered continuously or as needed by the the patient'; (D) 'non of the above; they are all true'; original keyed D (zero-based 3), from Pasted text(10).txt, graded item 4. Do not misrepresent the revised item as verbatim instructor wording. Source preservation is essential.

## Clinical quality safeguards
Maintain provenance: exact uploaded/instructor wording and answer keys in source archive, distinct from revised clinical-practice questions. Mark conflicts and explain them. No generic explanation disguised as individualized reasoning. Review distractors, one best answer, misleading negatives, typos, outdated guidance, ambiguous choices, CR/IR wording, skull floor anatomy, and medical safety. Distinguish OML/IR Waters relationship (about 37°) from AP axial Towne CR 30° to OML / 37° to IOML. Always use exact source where available and cite or link provenance.

## Exam UI contract
Clickable course/category/chapter/topic selector; selectable lengths (25/50/75/100/150 or all available); question types MCQ, true/false, multiple-response, dropdown, matching, scenarios, and image labeling when source images are licensed/available. Submit -> Correct/Incorrect -> detailed rationale for correct and wrong choices -> Next. Progress, score, completion results. Enumerate each missed question, user answer and correct answer; Review Missed Questions with teaching; Retake Missed Only and separate mastery score. Avoid duplicates, false counts and nonfunctional controls. Mobile responsive and accessible.

## Guide contract
Every chapter has substantial definitions, concepts, clinical significance, source-derived instructor review, important details, color-coded subtopics and tables, practical scenarios, quizzes. Patient Care includes specialties/functions, insurance HMO/PPO, Medicare/Medicaid, infection chain, organisms, transmission, immunity, care, ethics, medication, oxygen and emergencies. Positioning includes CR direction/angle AND centering for each projection, IR relationships, anatomy, spine obliques and laterals, Scotty dog, skull/facial/sinuses. Color code consistently, never rely on color alone.

## Future unified architecture — NOT YET IMPLEMENTED
- Single entrypoint: radiography-study-hub.html (or explicit approved home). Keep all current .html modules at their original URLs.
- Registry of courses/modules: each entry has id, title, chapters, question-bank location, guide location, provenance, source versions, validation status, and direct URL.
- Separate bank per course and topic; deduplicate by normalized prompt+options plus source identity. Stable question IDs. Keep source-original and editorial revisions distinct.
- Course-specific settings and progress storage; isolated exam sessions, missed-question records and retake mastery.
- Future 'Cumulative Board Prep' module combines validated, appropriately licensed questions across courses, with blueprint/category weighting and distinct results. Do not claim it is an official ARRT exam or copy protected exam content.
- Add new course PDFs, workbooks, professor notes, transcript and videos as evidence; extract and verify with source references, then add to registry and publish. Verify live GitHub Pages and actual start/submit/next/results/review/retake functionality.

## Mandatory next-chat workflow
1. Read this file and the current repository source, inventory all existing modules and commits.
2. Ask user for new uploaded course materials only when needed; recover prior Library files if referenced.
3. Audit active source and test question bank counts, key validity, duplicates, source integrity, explanations and accessibility.
4. Propose a bounded change; commit to main only with user authorization, preserving existing URLs and functionality.
5. Fetch committed source; test live Pages when browser/test tools permit; never claim browser tests unless performed.
6. Update this recovery file after EVERY substantive project change: dates, source inputs, commits, questions by course, validation, known issues and next actions.
7. Always provide direct exam URLs, commit SHA, recovery file link, and ready-to-paste continuation prompt.

## Current limitations and next actions
- Unified hub NOT yet built.
- Individualized teaching for every question NOT yet verified.
- Exact current inventory of all repository files and all uploaded course files NOT yet audited.
- Live browser functional tests NOT yet performed in this handoff.
- Next: inventory repository and build additive central hub with existing exams as category links, then gradually move to data-driven registry without breaking URLs; continue content QA.

## Owner clarification — 2026-12-15
The expansion explicitly applies to **every RAD / Radiography course**, not merely Patient Care. Patient Care is one existing module, not the parent course. All new course materials should have independent course/category selection, question bank, study guide, exam settings and progress, while contributing validated content to an eventual cumulative radiography board-prep exam.
