# Oncourse MCP — exam preparation in your AI assistant

Study for your exam without leaving Claude. Oncourse finds real exam-style practice questions in your course, shows them as an interactive quiz, and grades each answer with a full explanation. You can also search and open lessons, or review flashcards with images and cloze reveals.

Courses include medical (USMLE, NCLEX, MCAT, NEET PG), law (LSAT, Bar) and finance (CFA, CPA), among others.

## What's inside

- **Oncourse connector**: the remote MCP server at `https://api.getoncourse.ai/mcp`, run by Oncourse.
- **Skills**: `oncourse` (how to search and show quizzes, lessons and flashcards) and `onboarding` (connecting an account and choosing a course).

## Try it

- "Give me 5 LSAT logical reasoning questions"
- "Open a lesson on negligence"
- "Show me flashcards on cardiac drugs"

## Accounts

The tools work signed out with a short free daily preview. To study in your own courses, sign in with your Oncourse account when Claude asks. Sign-in uses OAuth in your browser; Claude never sees your password.

## Data

The plugin runs no local code. It sends your study requests (search terms, chosen course, quiz answers) to the Oncourse server above and nothing else. When you sign in, Oncourse links those requests to your account. See the [privacy policy](https://getoncourse.ai/policies/privacy) and [terms](https://getoncourse.ai/policies/tos).

## Support

hello@getoncourse.ai · https://getoncourse.ai


## Connect a remote MCP client

Use Streamable HTTP and the URL `https://api.getoncourse.ai/mcp` in your client's custom connector settings. Availability depends on the client and your workspace plan.

For Claude Code:

```sh
claude mcp add --transport http oncourse https://api.getoncourse.ai/mcp
```

Choose a course from `oncourse_courses`, then start a session with `oncourse_start_session`. The server advertises the current tool schemas. Sign in through your client's OAuth flow when requested; never paste passwords or tokens into chat.

## Package scope

This public repository distributes the connector manifest and study skills. The production backend is hosted by Oncourse and is not included here. The MIT license applies to these distribution files, not to the hosted course content or service. No credentials are bundled.

Interactive widgets require an MCP Apps-compatible host. Directory submission does not imply approval by OpenAI, Anthropic or another client provider. Guest previews are limited; paid course access depends on your Oncourse account. Study tools retrieve existing content; do not assume that attempts or flashcard progress are saved.

Landing page and connection guide: https://getoncourse.ai/plugins/
