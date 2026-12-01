---
name: onboarding
description: Connect an Oncourse account and select an enrolled course when the user asks to set up Oncourse.
---

# Set up Oncourse

Call `oncourse_courses`. If authentication is requested, use the host's sign-in flow; never collect credentials in chat.

Use the exam already named by the user when it matches an enrolled course. Otherwise ask which returned course they want. Pass its ID to `oncourse_start_session` and retain the returned session ID for study tools.

Explain the available next steps briefly: find lessons, practice existing multiple-choice questions, or review existing flashcards. If setup interrupted an existing study request, continue that request. Do not promise a library browser, resource mentions, account-plan tools or saved progress unless the connected server advertises them.
