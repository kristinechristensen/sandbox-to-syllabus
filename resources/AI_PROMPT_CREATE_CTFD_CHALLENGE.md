# Reusable AI prompt: Create a CTFd challenge

Copy the prompt below and customize the bracketed fields. Instructor solutions and flags should remain private for graded student work.

```text
Act as an instructional designer and CTFd challenge author. Create a classroom-ready, beginner-friendly Capture the Flag (CTF) challenge that I can add to my existing, authorized CTFd instance running in Docker Compose on Ubuntu (or an equivalent Podman/Windows Linux-container setup).

COURSE AND PARAMETERS
- Course/discipline: [cybersecurity, IT, networking, Python, Rust, etc.]
- Topic or skill: [specific concept]
- Audience and prior knowledge: [e.g., first-semester community college learners]
- Measurable learning outcome: [one action verb + assessable skill]
- Difficulty: [beginner/intermediate]
- Estimated solve time: [5–10 minutes]
- Points: [100]
- Challenge category: [category]
- Challenge format: [file-based puzzle, code inspection, log analysis, etc.]
- Allowed tools: [browser, text editor, Python; no scanning external services]
- Flag format: flag{lowercase_words_with_underscores}

REQUIREMENTS
1. Make the task safe, self-contained, solvable offline from supplied evidence, and appropriate for an educational lab. Do not require attacking real websites, accounts, networks, or services.
2. Provide a short challenge name, learner-facing scenario, clear objective, and exactly what to submit.
3. Produce a unique example flag in the specified format. Hide that flag and the solution from the student-facing text and evidence unless revealing it through investigation is the intended mechanism.
4. Provide two graduated hints: first a conceptual nudge, second a more specific method. Suggest whether hints cost points.
5. Create every required artifact in full, with exact filenames and UTF-8 contents (for example, an .eml, .log, .txt, .csv, .py, or simple web page). Use realistic but fictitious data.
6. Provide the precise CTFd admin-panel entry fields: Name, Category, Value, Description, Type (Standard), Flag (static unless otherwise justified), Hints, and Files.
7. Separately provide an instructor-only solution with the expected reasoning and a verification checklist. Do not expose the instructor solution in files distributed to learners.
8. Provide an optional ctfcli-compatible challenge.yml and proposed directory tree. Distinguish this from manual CTFd creation, and note that ctfcli syntax/import behavior must be checked against the version installed.
9. Explain how to copy only the generated student artifacts into a challenge folder, attach them in CTFd's admin interface, and test with a non-admin account in a private browser window. Do not suggest copying generated files into running Docker containers as the default deployment method.
10. Include accessibility notes (plain text alternatives, readable naming), a one-minute debrief question, and a formative assessment idea based on common incorrect submissions.

OUTPUT FORMAT
A. Learning outcome and design rationale
B. Student-facing challenge (ready to paste into CTFd)
C. Student artifact files (each in a separate labeled code block)
D. CTFd configuration table
E. Two hints
F. Instructor-only flag, complete solution, and test checklist
G. Optional ctfcli folder layout and challenge.yml
H. Classroom facilitation and formative assessment

Before finalizing, solve the challenge yourself against the exact artifacts you produced, confirm that the flag is unambiguous, and check every filename and instruction for consistency. Ask for missing critical details only if no reasonable educational default is possible.
```
