# Gemini Course Builder

A suite of browser-based tools for designing, editing, packaging, and reviewing eLearning courses generated with Google Gemini. No server, no build step -- just open the HTML files in your browser.

## Tools

| Tool | File | Description |
|------|------|-------------|
| **Prompt Wizard** | `AI Prompt Wizard.html` | Build customized Gemini prompts for eLearning course generation by selecting interactive components (quizzes, simulations, flashcards, etc.). |
| **Live HTML Editor** | `Live HTML Content Editor 0_13.html` | Upload a Gemini-generated HTML course and add images, audio, and video without touching code. Includes a WYSIWYG text editor. |
| **Course Builder** | `Multi-Module Course Builder v5.html` | Combine multiple HTML course modules into a single navigable course with back/next buttons, gated content, and auto-advance. |
| **SCORM Packager** | `SCORM Packager_v3_1.html` | Turn a course folder into a SCORM 1.2 package (.zip) ready for upload to any LMS. Automatically injects completion tracking. |
| **Course Reviewer** | `Web-Course-Reviewer.html` | Review eLearning modules by annotating elements with comments, capturing screenshots, and exporting feedback as an annotated HTML file or PDF. |

## Workflow

1. **Build your prompt** with the Prompt Wizard.
2. **Paste into Gemini** (use Gemini 2.5 Pro with Canvas) and upload supporting documents.
3. **Iterate** with Gemini to refine the course.
4. **Save the code** as a `.html` file.
5. *(Optional)* **Add media** using the Live HTML Editor.
6. *(Optional)* **Combine modules** using the Course Builder.
7. **Package for LMS** with the SCORM Packager.
8. *(Optional)* **Get feedback** with the Course Reviewer.

See [How to Design and Deploy AI Courses.pdf](How%20to%20Design%20and%20Deploy%20AI%20Courses.pdf) for the full walkthrough.

## Roadmap

The tools are being consolidated into a single unified application. See [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) for the detailed phased plan with 25 GitHub issues.

## Requirements

- A modern web browser (Chrome, Edge, or Firefox)
- No server or installation required -- open the HTML files directly from your filesystem
