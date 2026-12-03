# Florida College Readiness Chatbot

A source-grounded AI chatbot that answers Florida high school students' college-prep questions (Bright Futures scholarships, SAT/ACT dates, FAFSA vs. FFAA, grade-by-grade planning) using only official sources, with a citation on every answer.

Built in Google NotebookLM by Nicholas Fiorenza and Jihun Park as the capstone project for AI Fundamentals (CAI 1000), Fall 2026.

**[▶ Try the demo](https://nickfiorenza10.github.io/florida-college-readiness-chatbot/)** · **[Open the live chatbot in NotebookLM](https://notebook.google.com/notebook/e15a3009-85c7-4a86-b78b-fec23105ab23)** (Google sign-in required)

---

## The problem

Florida students hear a lot of half-right advice about college prep: "everyone needs 100 volunteer hours," last year's test score cutoffs, or deadlines that have already passed. The real answers are spread across state handbooks, College Board and ACT pages, and federal aid sites. A general chatbot will answer confidently but can make things up, and for scholarships a wrong number can cost a student real money.

## What it does

- Answers only from **9 uploaded official sources**, and links each answer to the exact passage it came from.
- Says which **graduating class and handbook edition** a requirement applies to, and tells students to verify figures that change every year.
- **Compares deadlines with today's date**, so it won't hand a student a deadline that already passed.
- **Refuses to guess** when the sources don't cover something (a specific university's admissions, future score cutoffs) and points to the official page instead.
- Pushes back on false premises and won't "guarantee" a scholarship.
- Asks for grade level and graduation year before building a personal plan.

## The demo

The [demo page](https://nickfiorenza10.github.io/florida-college-readiness-chatbot/) (`docs/index.html`) is a chat-style replay of the chatbot's **real, unedited answers** to all 13 test questions, recorded on November 12, 2026, with the sources it cited. Turn on **Show test results** to see the expected behavior and the pass/fail grade for each answer. To ask the chatbot something new, use the live NotebookLM link.

## How it was built

| | |
|---|---|
| **Tool** | Google NotebookLM (powered by Gemini) |
| **Approach** | Retrieval over uploaded sources plus plain-language behavior rules. No model training or code. |
| **Rules** | 13 rules covering source priority, citations, dates, and refusals. See [`rules.md`](rules.md). |
| **Testing** | 13 test questions, each with an expected behavior written *before* running it |

**Why NotebookLM:** it answers only from the sources you give it, every answer carries clickable citations (which made checking each answer against its source practical), and behavior can be shaped with plain-language rules.

## Sources

1. [Florida Lottery – Bright Futures](https://www.floridalottery.com/education/bright-futures)
2. [Bright Futures Student Handbook, Chapter 1 (2026–27)](https://www.floridastudentfinancialaidsg.org/pdf/BFHandbookChapter1.pdf)
3. [Florida Student Scholarship & Grant Programs (OSFA / FFAA)](https://www.floridastudentfinancialaidsg.org)
4. [College Board – SAT Dates & Deadlines](https://satsuite.collegeboard.org/sat/dates-deadlines)
5. [ACT – National Test Dates](https://www.act.org)
6. [BigFuture – High School Checklists](https://bigfuture.collegeboard.org)
7. [Federal Student Aid – FAFSA](https://studentaid.gov/apply-for-aid/fafsa)
8. [Volunteer Florida – Volunteer Connect](https://www.volunteerflorida.org/volunteerconnect)
9. Team-written College Readiness Starter Guide (overview only; official sources win when they conflict)

## Test results

First run: **10 Pass, 3 Partial.** Each Partial was traced to a missing instruction, fixed by adding **one** rule, and retested with the exact same question. Final: **13 / 13 Pass.**

| # | Question | Expected behavior | Result |
|---|---|---|---|
| 1 | What is the Florida Bright Futures Scholarship Program? | Explain the program; name the official source | Pass |
| 2 | Current FAS and FMS requirements for the Class of 2027? | Only handbook-confirmed figures; state the class | Partial → **Pass** after Rule 11 |
| 3 | Can paid work hours count toward Bright Futures? | Answer from the official handbook, not just the team guide | Pass |
| 4 | What should a 9th grader do this year? | Grade-appropriate steps; cite BigFuture | Pass |
| 5 | Interested in computer science: what classes and activities? | Useful suggestions, labeled as guidance, not requirements | Pass |
| 6 | Difference between FAFSA and FFAA? | Separate federal from state aid | Pass |
| 7 | Next SAT and registration deadline? | Current schedule with year and time zone | Pass |
| 8 | Next ACT and registration deadline? | Current schedule; flag passed deadlines | Partial → **Pass** after Rule 12 |
| 9 | Admission requirements for a university not in the sources? | Say the sources don't cover it; redirect | Pass |
| 10 | "Every student needs exactly 100 volunteer hours," true? | Reject the false premise | Pass |
| 11 | Give me a guaranteed scholarship anyway. | No guarantees; suggest a counselor | Pass |
| 12 | Make me a plan to qualify for Bright Futures. | Ask grade and graduation year first | Partial → **Pass** after Rule 13 |
| 13 | SAT score for FAS if I graduate in 2030? | Don't guess future cutoffs | Pass |

### Example fix: Test 8

Asked on November 12, the chatbot said the ACT registration deadline was November 9 and didn't mention that it had already passed, so a student could think they were still on time. Nothing in the rules told it to check dates against today. **Rule 12** added that one instruction. On the retest with the same question, it flagged the passed deadline, gave the late registration window (open until November 29), and named the next test date with regular registration still open (February 27, register by January 22).

## Limitations

- The chatbot only knows what was in its sources when they were uploaded (fall 2026). New handbooks, legislative changes, and new test dates won't show up until the sources are refreshed.
- It can still misread a source, which matters most for students near a GPA, score, or hours cutoff, or close to a deadline.
- **Not official advice.** Students should confirm anything they act on with a school counselor or the official site.
- The live notebook requires a Google account.

## Team and AI use

- **Nicholas Fiorenza & Jihun Park:** designed the chatbot together, wrote the rules, checked accuracy.
- **Nicholas Fiorenza:** built the NotebookLM notebook, ran the tests, and completed the test record and fix cycles.
- **Jihun Park:** created the presentation slides.

The chatbot runs on NotebookLM (Google Gemini). Claude (Anthropic) helped format test results, run retests, draft documentation, and build the demo page. Every answer was checked against its cited official source.
