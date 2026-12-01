---
name: oncourse
description: Find and display Oncourse practice quizzes, lessons and flashcards for a learner's enrolled exam course.
---

# Study with Oncourse

Use the host's account connection flow when a tool requests sign-in. Never ask for credentials in chat. Signed out, the study tools give a short free daily preview; sign-in unlocks the learner's own courses.

Call `oncourse_courses`, choose the enrolled course matching the request, then `oncourse_start_session`. Use that session ID for study calls; start a new session when changing courses. Do not invent course or content IDs.

Load `oncourse_load_skill` with `quiz-builder`, `lesson-finder` or `flashcard-finder` for the current course's maintained guidance. Tool schemas determine which inputs are supported.

- Quizzes: `oncourse_search_quiz_questions`, choose relevant returned IDs, then `oncourse_show_custom_quiz`. Supply a new UUID operationId for an intentional new quiz; reuse it with identical inputs on retries. Never claim questions appeared before a successful result containing questions.
- Lessons: `oncourse_search_lessons`, then `oncourse_show_selected_lessons`. Use `oncourse_open_lesson` when the learner selects one or requests its content. Its body and exercises go directly to the viewer; do not pretend to have read widget-only content.
- Cards: `oncourse_search_flashcards`, then `oncourse_show_selected_flashcards` with selected IDs. Answers reveal inside the viewer.

Report shortages or failures honestly. Current tools retrieve existing content and save quiz templates; generation, uploads, saved attempts and card scheduling are not enabled. Do not claim practice progress was saved. Do not call tools absent from the advertised list.

Diagrams and illustrations render inside the study viewer. Mermaid fences in the host's chat transcript may not render. A host that lacks MCP Apps can display model-visible question prompts and lesson titles, but cannot display widget-only lesson bodies or answers.
