# EduGuide – AI-Powered Student Learning Assistant

EduGuide is an AI-powered educational assistant built with **Botpress** for **UN Sustainable Development Goal 4: Quality Education**.

It is designed to help students understand academic concepts, prepare for examinations, create study plans, and develop effective learning habits through a conversational interface.

## Problem Statement

Students may not always have access to personalized learning guidance, timely explanations of difficult concepts, structured revision plans, or practical study strategies. EduGuide aims to make this support more accessible through an AI-powered assistant.

## Objectives

- Provide accessible academic guidance through a conversational assistant.
- Explain difficult concepts in clear, student-friendly language.
- Support examination preparation and revision.
- Generate study plans based on a student's goals and available time.
- Encourage effective learning habits and time management.

## Features

- **AI Tutor:** Explains academic concepts using simple language and examples.
- **Exam Preparation:** Helps students organize revision and prepare for examinations.
- **Personalized Study Planner:** Creates study schedules based on subjects, goals, and available time.
- **Learning Recommendations:** Suggests learning techniques and educational resources.
- **Memory and Personalization:** Uses information explicitly shared by a student, where supported by the configured agent memory.
- **Scope and Safety Guidance:** Keeps conversations focused on education and handles unrelated or unsuitable requests appropriately.
- **Knowledge Support:** Uses configured FAQs and selected educational websites as knowledge sources.

## Technology Stack

- **Botpress:** Agent configuration and conversational workflow platform.
- **Botpress AI / language model capabilities:** Natural-language understanding and response generation.
- **Botpress Knowledge Base:** FAQs and configured web-search sources.
- **Botpress Webchat:** Student-facing chat interface.
- **GitHub:** Project documentation, test cases, and supporting materials.

> **Implementation note:** EduGuide is configured as a Botpress cloud agent. This repository documents the project and its configuration; it does not claim to contain a separately implemented React, Node.js, or database application.

## Repository Contents

- `docs/implementation-guide.md` – Project configuration and implementation overview.
- `docs/test-cases.md` – Functional test scenarios and observed behavior.
- `screenshots/` – Project and chatbot screenshots (to be added).
- `docs/Project-Report.docx` and `docs/Project-Report.pdf` – Final report files (to be added after report preparation).

## Testing

The agent was preview-tested for:
- Greeting and explaining its capabilities.
- Explaining a basic academic concept (photosynthesis).
- Asking for relevant details before creating an examination preparation plan.
- Redirecting an unrelated request (cricket news) back to educational topics.
- Creating a seven-day Python study plan based on the student's available time and learning goal.

See [the test cases](docs/test-cases.md) for details.

## Setup and Access

EduGuide is configured in Botpress Cloud. To run or inspect the live assistant, use the Botpress Webchat link supplied by the project owner. A public demo link will be added here once it is finalized.

## Future Scope

- Add curated subject-wise learning materials and notes.
- Expand the knowledge base with verified academic resources.
- Improve personalization through additional student learning preferences.
- Add more subject-specific practice and revision activities.
- Gather feedback from students and refine responses.

## Project Alignment

**SDG 4 – Quality Education:** EduGuide supports access to learning assistance and encourages inclusive, effective learning opportunities.

---

Developed as an academic project by **Praneet Shrikrushna Revandkar**.
