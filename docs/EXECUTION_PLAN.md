# Execution Plan: ISTQB Study Kit

## Product Goal

Build a public, beginner-friendly ISTQB Foundation Level learning product that helps people study, practice, and know when they are exam-ready.

This repository should become more than notes. It should show that you can identify a real learner problem, design a useful solution, organize technical content, and ship improvements in public.

## Target User

Primary users:

- career changers who want to enter QA/testing
- junior QA engineers preparing for ISTQB CTFL
- students who feel overwhelmed by the official syllabus
- people who need practice questions with clear explanations

Main user problem:

> "I have the official materials, but I do not know what to focus on, how to study, or whether I am ready for the exam."

## Product Promise

The repository should promise one simple outcome:

> Learn the ISTQB Foundation Level syllabus with structured notes, practice questions, explanations, checklists, and mock exams.

Avoid positioning the project as an exam dump. The value should be learning, understanding, and preparation.

## Core Product Pillars

### 1. Structured Learning

Each chapter should make the syllabus easier to understand.

Every topic page should include:

- plain-English explanation
- why the topic matters in real QA work
- key terms
- common mistakes
- quick recap
- practice questions

### 2. Active Practice

Learners should not only read. They should test themselves.

Practice content should include:

- chapter quizzes
- mixed-topic quizzes
- mock exams
- answer explanations
- references to syllabus topics
- weak-area checklist

### 3. Exam Readiness

Users should know whether they are ready.

Readiness tools should include:

- 2-week study plan
- 4-week study plan
- exam-day checklist
- score tracker
- topic confidence checklist
- mock exam review template

### 4. Portfolio Quality

The repository should help you look employable.

It should demonstrate:

- product thinking
- documentation quality
- content architecture
- beginner-focused UX
- GitHub project maintenance
- later, frontend development through an interactive app

## MVP Scope

The first public version should be useful without requiring a web app.

MVP deliverables:

- polished README
- organized official materials folder
- chapter folders for CTFL v4
- study guide
- glossary
- study checklists
- at least 60 original practice questions
- answer explanations for every question
- one 40-question mock exam
- contribution guide
- first GitHub release

Do not build these in the MVP:

- user accounts
- paid features
- AI tutor
- backend database
- multiple certifications
- mobile app

## Recommended Repository Structure

```text
ISTQB/
├── README.md
├── docs/
│   ├── PRODUCT_PLAN.md
│   ├── EXECUTION_PLAN.md
│   ├── STUDY_GUIDE.md
│   ├── CONTRIBUTING.md
│   └── CHANGELOG.md
├── official-materials/
│   └── foundation-level/
├── content/
│   └── ctfl-v4/
│       ├── 01-fundamentals/
│       ├── 02-testing-throughout-the-lifecycle/
│       ├── 03-static-testing/
│       ├── 04-test-analysis-and-design/
│       ├── 05-managing-test-activities/
│       └── 06-test-tools/
├── quizzes/
│   ├── chapter-quizzes/
│   └── mock-exams/
└── app/
```

## 30-Day Build Plan

### Week 1: Make the Repository Trustworthy

Goal: turn the folder from a PDF collection into a real learning product.

Tasks:

- create clean folder structure
- move official PDFs into `official-materials/foundation-level`
- create chapter folders
- improve README with product promise and study path
- add study guide skeleton
- add glossary skeleton
- add contribution guide

Definition of done:

- a visitor understands what the project is in 30 seconds
- the repo structure looks intentional
- the project can be safely published on GitHub

### Week 2: Create Original Learning Content

Goal: make the repo useful even before quizzes or an app.

Tasks:

- write summaries for all six CTFL chapters
- add key terms for each chapter
- add common mistakes for each chapter
- create quick recap sections
- connect each chapter to real QA work examples

Definition of done:

- a beginner can study from the repo without opening every PDF first
- all content is original, not copied from official materials

### Week 3: Add Practice and Feedback

Goal: help learners check understanding.

Tasks:

- write at least 10 original questions per chapter
- add answer explanations for every option
- add a 40-question mock exam
- add a score interpretation guide
- add weak-area review checklist

Definition of done:

- users can practice actively
- wrong answers become learning moments

### Week 4: Launch Publicly

Goal: publish a polished v1 that can support your portfolio.

Tasks:

- initialize Git if needed
- create GitHub repository
- add GitHub topics
- publish `v0.1.0` release
- add project board or roadmap issues
- write a LinkedIn post explaining the project
- invite feedback from QA/testing communities

Definition of done:

- repo is public
- README is strong
- first release exists
- project has clear next steps

## Interactive App Roadmap

After the content MVP is useful, build a lightweight app.

Best first app features:

- quiz mode
- mock exam timer
- score summary
- weak-topic results
- local progress tracking
- flashcards

Recommended app stack:

- React or Next.js for the frontend
- static JSON or Markdown as content source
- no login for the first version
- deploy with GitHub Pages, Vercel, or Netlify

The app should reuse the repository content instead of creating a separate content system too early.

## GitHub Growth Strategy

You cannot guarantee being "top of downloads," but you can make the project discoverable and worth starring.

Do these:

- use a clear repo name such as `istqb-study-kit` or `istqb-ctfl-study-guide`
- add GitHub topics: `istqb`, `ctfl`, `qa`, `software-testing`, `exam-prep`, `testing`
- write a README with keywords learners search for
- add screenshots once the app exists
- publish releases with clear changelogs
- create beginner-friendly issues labeled `good first issue`
- accept community question contributions
- share progress consistently on LinkedIn
- post in relevant QA communities without spamming

Good GitHub success metrics:

- stars
- forks
- contributors
- issue discussions
- release downloads
- repeat visitors
- people saying the repo helped them study

## Legal and Trust Rules

Important:

- keep official PDFs clearly separated
- credit official ISTQB materials
- do not copy large parts of the syllabus into notes
- write explanations in your own words
- create original practice questions
- avoid claiming the project is officially endorsed by ISTQB unless it is

Trust is a product feature. A learning repo must be accurate, honest, and respectful of copyright.

## Portfolio Story

When recruiters ask about this project, describe it like this:

> "I built an open-source ISTQB study product for beginner QA engineers. I structured the official learning path into original notes, quizzes, mock exams, and later an interactive practice app. The project demonstrates product thinking, documentation, frontend development, and user-focused learning design."

Portfolio outcomes to show:

- before/after repository structure
- roadmap and issues
- released versions
- README quality
- quiz data model
- app screenshots
- tests if an app is built
- user feedback

## Next Immediate Tasks

1. Rename `Foundation Level` to `official-materials/foundation-level`.
2. Create CTFL chapter folders under `content/ctfl-v4`.
3. Add `docs/STUDY_GUIDE.md`.
4. Add `docs/CONTRIBUTING.md`.
5. Add `docs/CHANGELOG.md`.
6. Write the first chapter summary.
7. Create the first 10 original practice questions.
8. Initialize Git and prepare the first commit.

