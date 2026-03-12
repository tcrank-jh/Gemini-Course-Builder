# Gemini Course Builder -- Unified App Implementation Plan

This document breaks the consolidation of 5 standalone HTML tools into a single application into discrete, shippable phases. Each phase contains features, and each feature is decomposed into GitHub-ready issues.

---

## Phase 1: Foundation (App Shell & Shared Infrastructure)

Build the skeleton that all tools will live inside. Nothing user-facing changes yet -- the original standalone files still work. This phase produces a new `index.html` with navigation, shared utilities, and a placeholder for each tool.

### Feature 1.1: App Shell with Sidebar Navigation

#### Issue 1.1.1: Create the single-file HTML scaffold with CDN imports

**User need:** As a course designer, I need a single file I can double-click to open all my tools in one place, instead of juggling 5 separate HTML files.

**Acceptance criteria:**
- A new `index.html` exists at the project root.
- It loads Tailwind CSS, Google Fonts (Poppins + Inter), Quill, JSZip, FileSaver.js, html2canvas, and html2pdf from CDNs.
- Tailwind is configured with `darkMode: 'class'`.
- The file opens in Chrome, Edge, and Firefox without errors when loaded from the local filesystem (no server required).
- No existing standalone HTML files are modified or deleted.

**Technical context:**
- Single HTML file with all CSS/JS inline or via CDN `<script>`/`<link>` tags.
- CDN libraries: Tailwind (`cdn.tailwindcss.com`), Quill 1.3.6, JSZip 3.10.1, FileSaver 2.0.5, html2canvas 1.4.1, html2pdf 0.10.1.
- Tailwind config block must appear after the Tailwind CDN script.

**Constraints:**
- Total file size should stay under 200KB of authored HTML/CSS/JS (CDN resources are external).
- Must work offline once CDN resources are cached by the browser.
- No build step, no `npm`, no bundler.

**Non-functional requirements:**
- Graceful degradation if a CDN fails to load (tools that don't need that library should still work).
- Console should be free of errors/warnings on initial load.

---

#### Issue 1.1.2: Build the sidebar navigation and view-switching controller

**User need:** As a course designer, I need to switch between tools quickly without losing my work in any of them.

**Acceptance criteria:**
- A left sidebar lists 6 navigation items: Getting Started, Prompt Wizard, HTML Editor, Course Builder, SCORM Packager, Course Reviewer.
- Clicking a nav item shows the corresponding `<div id="view-{name}">` and hides all others.
- The active nav item is visually highlighted.
- On mobile (< 768px), the sidebar collapses into a hamburger menu.
- Switching views does NOT reset the state of hidden views (they use `display: none`, not DOM removal).
- The "Getting Started" view is shown by default on load.

**Technical context:**
- Each view is a `<div class="tool-view hidden">` container.
- Navigation controller is a small JS module that toggles the `hidden` class.
- Sidebar uses Tailwind responsive utilities (`md:flex`, `hidden`, etc.).

**Constraints:**
- View switching must be instantaneous (< 16ms, no layout thrashing).
- Sidebar width: 240px on desktop, full-width overlay on mobile.

**Non-functional requirements:**
- Keyboard accessible: Tab through nav items, Enter/Space to activate.
- `aria-current="page"` on the active nav link for screen readers.

---

#### Issue 1.1.3: Add a dark mode toggle to the app header

**User need:** As a course designer, I want to switch between light and dark themes to reduce eye strain during long editing sessions.

**Acceptance criteria:**
- A sun/moon toggle button appears in the top-right header area.
- Clicking it toggles the `dark` class on `<html>`.
- The preference is saved to `localStorage` under key `gcb_theme`.
- On load, the saved preference is applied. If no preference exists, the system preference (`prefers-color-scheme`) is used.
- All shared shell elements (sidebar, header, notification area) respond to dark mode.

**Technical context:**
- Tailwind's `darkMode: 'class'` strategy.
- `window.matchMedia('(prefers-color-scheme: dark)')` for system detection.
- `localStorage.getItem('gcb_theme')` / `setItem`.

**Constraints:**
- Theme toggle must not cause a flash of unstyled content (FOUC). The theme class must be applied before the first paint -- use a small inline `<script>` in `<head>`.

**Non-functional requirements:**
- Toggle button must have `aria-label` describing its current state.
- Transition between themes should be smooth (CSS `transition` on `background-color` and `color`).

---

### Feature 1.2: Shared JavaScript Utilities

#### Issue 1.2.1: Implement `readFileAsText(file)` shared helper

**User need:** As a developer maintaining this app, I need a single, reliable file-reading utility instead of 4 duplicate implementations scattered across tools.

**Acceptance criteria:**
- A global function `GCB.readFileAsText(file)` returns a `Promise<string>`.
- It rejects with a descriptive `Error` if the `FileReader` fails.
- The SCORM Packager, HTML Editor, Course Builder, and Course Reviewer all use this shared function (no local `readFileAsText` duplicates).

**Technical context:**
- Wraps the `FileReader` API in a Promise.
- Exposed on a `window.GCB` namespace object to avoid global pollution.
- Used by: SCORM Packager (reading `index.html` for script injection), HTML Editor (loading uploaded HTML), Course Builder (reading module files), Course Reviewer (loading uploaded HTML).

**Constraints:**
- Must handle files up to 50MB without hanging the UI (FileReader is async, so this is inherent).
- Must not leak `FileReader` instances (no persistent references after resolution).

**Non-functional requirements:**
- Errors must include the file name in the message for debuggability.

---

#### Issue 1.2.2: Implement `downloadBlob(blob, filename)` shared helper

**User need:** As a developer, I need a single download utility instead of 4 different blob-download patterns.

**Acceptance criteria:**
- `GCB.downloadBlob(blob, filename)` creates a temporary `<a>` element, triggers a download, and cleans up the object URL.
- Works in Chrome, Edge, and Firefox.
- Used by: HTML Editor (downloading edited HTML), Course Builder (downloading `index.html`), SCORM Packager (downloading zip), Course Reviewer (downloading annotated HTML).

**Technical context:**
- Uses `URL.createObjectURL` + `<a>` click + `URL.revokeObjectURL`.
- Replaces: Editor's manual link creation, Builder's link creation, SCORM Packager's `saveAs()` call (FileSaver.js can be removed if this works reliably), Reviewer's blob download.

**Constraints:**
- Must handle blobs up to 500MB (SCORM packages with media can be large).
- Object URL must be revoked within 1 second of download initiation to prevent memory leaks.

**Non-functional requirements:**
- If `URL.createObjectURL` is unavailable (very old browsers), log a clear error to console.

---

#### Issue 1.2.3: Implement `showNotification(message, type, duration)` shared helper

**User need:** As a course designer, I want consistent, non-intrusive feedback when actions succeed or fail across all tools.

**Acceptance criteria:**
- `GCB.notify(message, type, duration)` displays a toast notification.
- `type` is one of: `'success'`, `'error'`, `'info'`.
- `duration` defaults to 3000ms. The notification auto-dismisses after the duration.
- Notifications appear in a fixed position (top-right of the main content area).
- Multiple notifications stack vertically.
- Replaces: Prompt Wizard's `copyFeedback` div, SCORM Packager's `statusArea`, Course Builder's `messageBox`, HTML Editor's inline feedback, Reviewer's `btn-save` text swap.

**Technical context:**
- A fixed-position container `<div id="gcb-notifications">` in the app shell.
- Each notification is a dynamically created child div with Tailwind classes for styling.
- Auto-removed from DOM after fade-out animation completes.

**Constraints:**
- Maximum 5 notifications visible at once; oldest is dismissed if limit is exceeded.
- Animation must not trigger layout reflows (use `transform`/`opacity` only).

**Non-functional requirements:**
- Notifications must have `role="alert"` for screen reader announcements.
- Must support dark mode colors.

---

#### Issue 1.2.4: Implement `copyToClipboard(text)` shared helper

**User need:** As a course designer, I need a reliable way to copy generated prompts to my clipboard.

**Acceptance criteria:**
- `GCB.copyToClipboard(text)` returns a `Promise<boolean>`.
- Uses `navigator.clipboard.writeText` when available.
- Falls back to a hidden `<textarea>` + `document.execCommand('copy')` when the Clipboard API is unavailable (e.g., `file://` protocol).
- Returns `true` on success, `false` on failure.
- Used by: Prompt Wizard's copy button.

**Technical context:**
- The Clipboard API requires a secure context (`https://` or `localhost`). Since this app runs from `file://`, the fallback is critical.
- The existing Prompt Wizard already has both paths; this consolidates them.

**Constraints:**
- Must work on `file://` protocol in Chrome, Edge, and Firefox.
- The fallback textarea must not cause visible scroll jumps.

**Non-functional requirements:**
- Must not leave orphaned DOM elements (textarea cleanup on both success and failure paths).

---

## Phase 2: Tool Migration (Prompt Wizard + SCORM Packager)

Migrate the two simplest tools first. They have no iframes, no complex state, and minimal DOM. This validates the shell architecture before tackling the harder tools.

### Feature 2.1: Prompt Wizard Migration

#### Issue 2.1.1: Migrate Prompt Wizard HTML into `#view-prompt`

**User need:** As a course designer, I want to build my Gemini prompt from within the unified app instead of opening a separate file.

**Acceptance criteria:**
- The Prompt Wizard UI (prompt display area, copy button, checkbox grid) renders inside `#view-prompt`.
- All existing functionality works: checking/unchecking options updates the prompt in selection order, copy button copies to clipboard, feedback message appears on copy.
- The tool's JS is wrapped in an IIFE to avoid variable name collisions with other tools.
- The standalone `AI Prompt Wizard.html` file is NOT deleted (kept for reference).

**Technical context:**
- HTML moves into `<div id="view-prompt" class="tool-view hidden">`.
- JS wraps in `(function(GCB) { ... })(window.GCB);` receiving shared utilities.
- Copy button calls `GCB.copyToClipboard()` instead of local implementation.
- Feedback uses `GCB.notify()` instead of the local `copyFeedback` div.
- Element IDs are prefixed with `pw-` to avoid collisions (e.g., `pw-prompt-display`, `pw-copy-button`).

**Constraints:**
- Prompt text content must be identical to the original -- no accidental whitespace or newline changes.
- Checkbox selection order must be preserved exactly as in the original.

**Non-functional requirements:**
- Dark mode must work on all Prompt Wizard elements.
- No console errors when switching to/from this view.

---

#### Issue 2.1.2: Refactor prompt data into a top-level config object

**User need:** As a team lead, I want to easily edit the base prompt and component prompts without digging through JavaScript logic.

**Acceptance criteria:**
- All prompt text (base + 8 components) is defined in a single `PROMPT_CONFIG` object at the top of the Prompt Wizard IIFE.
- The `optionDetails` array (labels + IDs) is also part of this config.
- Changing a prompt's text in the config object is the only edit needed to update the UI.
- No prompt text is hardcoded in the `updatePrompt()` function body.

**Technical context:**
- Currently, `prompts` and `optionDetails` are defined inside the `DOMContentLoaded` callback. Move them to the top of the IIFE scope.

**Constraints:**
- Config object must be valid JS (no template literal issues with backticks in prompt text).

**Non-functional requirements:**
- Config should have a brief inline comment explaining its structure for future editors.

---

#### Issue 2.1.3: Add a "Custom Component" textarea to the Prompt Wizard

**User need:** As a course designer, I want to add my own custom instructions to the generated prompt without editing code.

**Acceptance criteria:**
- Below the checkbox grid, a textarea labeled "Custom Component" allows free-text input.
- Custom text is appended to the end of the generated prompt (after all checked components).
- If the textarea is empty, nothing is appended.
- The custom text area persists its content while switching between views (not cleared on view hide).
- Custom text is included when the user clicks "Copy Prompt".

**Technical context:**
- A `<textarea>` element with an `input` event listener that calls `updatePrompt()`.
- The `updatePrompt()` function appends `customTextarea.value` after iterating `checkedOrder`.

**Constraints:**
- Textarea max length: 5000 characters (with a visible character counter).
- Must not break the prompt if the user enters special characters, backticks, or HTML.

**Non-functional requirements:**
- Textarea must support dark mode.
- Placeholder text: "Add your own custom instructions here..."

---

### Feature 2.2: SCORM Packager Migration

#### Issue 2.2.1: Migrate SCORM Packager HTML/JS into `#view-scorm`

**User need:** As a course designer, I want to create SCORM packages from within the unified app.

**Acceptance criteria:**
- The SCORM Packager UI (title input, folder selector, generate button, status area) renders inside `#view-scorm`.
- All existing functionality works: folder selection, index.html detection, SCORM connector injection, manifest generation, zip creation, and download.
- Uses `GCB.readFileAsText()` instead of local `readFileAsText`.
- Uses `GCB.downloadBlob()` instead of `saveAs()` from FileSaver.js.
- Uses `GCB.notify()` instead of local `showStatus`.
- Element IDs are prefixed with `scorm-` (e.g., `scorm-course-title`, `scorm-create-btn`).
- JS is wrapped in an IIFE.

**Technical context:**
- The SCORM connector script content (the string template for `scorm-connector.js`) stays as a const inside the IIFE.
- `generateManifest()` and `injectScript()` helper functions move inside the IIFE.
- FileSaver.js CDN import can be removed from `<head>` if `GCB.downloadBlob()` fully replaces it.

**Constraints:**
- Generated SCORM packages must be byte-identical in structure to those produced by the standalone tool (same manifest format, same script injection point).
- Must handle course folders with up to 500 files.

**Non-functional requirements:**
- The "Packaging..." disabled state on the button must prevent double-clicks.
- Errors during zip generation must be caught and displayed via `GCB.notify()`, not silently swallowed.

---

#### Issue 2.2.2: Add a progress bar to SCORM zip generation

**User need:** As a course designer packaging a large course with many media files, I want to see progress so I know the app hasn't frozen.

**Acceptance criteria:**
- A progress bar appears below the "Create SCORM Package" button during zip generation.
- The bar fills from 0% to 100% based on JSZip's progress callback.
- The percentage is displayed as text inside or next to the bar.
- The bar disappears after the download completes or if an error occurs.

**Technical context:**
- JSZip's `generateAsync()` accepts a second argument: `{ type: 'blob' }, function onUpdate(metadata) { ... }`.
- `metadata.percent` gives a 0-100 value.
- The progress bar is a `<div>` with a width set via inline style.

**Constraints:**
- Progress updates must not cause excessive DOM reflows. Update at most every 100ms (debounce the callback).

**Non-functional requirements:**
- Progress bar must be accessible: use `role="progressbar"`, `aria-valuenow`, `aria-valuemin="0"`, `aria-valuemax="100"`.
- Must support dark mode.

---

## Phase 3: Tool Migration (HTML Editor)

The HTML Editor is the most complex tool (iframe management, Quill integration, media uploads, undo/redo, image settings modal). It gets its own phase.

### Feature 3.1: HTML Editor Core Migration

#### Issue 3.1.1: Migrate HTML Editor HTML structure into `#view-editor`

**User need:** As a course designer, I want to add media and edit text in my HTML courses from within the unified app.

**Acceptance criteria:**
- The HTML Editor UI (upload view, editor view with iframe, floating toolbar, text editor container, image settings modal, hidden file inputs) renders inside `#view-editor`.
- The upload flow works: selecting an HTML file loads it into the sandboxed iframe.
- The editor view shows with undo/redo buttons and the "Download Website" button.
- Element IDs are prefixed with `ed-` (e.g., `ed-editor-iframe`, `ed-upload-btn`).
- JS is wrapped in an IIFE.

**Technical context:**
- The iframe (`ed-editor-iframe`) must have `sandbox="allow-scripts allow-same-origin allow-forms"`.
- The floating toolbar and text editor container are positioned absolutely relative to the view container, not the body.
- The Quill editor container and toolbar must have unique IDs to avoid conflicts.
- File inputs (`ed-html-upload-input`, `ed-image-upload-input`, etc.) are hidden and triggered programmatically.

**Constraints:**
- The iframe must resize dynamically to match its content height (ResizeObserver).
- The view container must be scrollable when the iframe content is tall.

**Non-functional requirements:**
- Switching away from the editor view and back must preserve the iframe content and editing state.
- No memory leaks from ResizeObserver (disconnect on view teardown if needed).

---

#### Issue 3.1.2: Fix Quill re-instantiation bug

**User need:** As a course designer editing text, I don't want the editor to leak memory or behave erratically after multiple edit sessions.

**Acceptance criteria:**
- Quill is instantiated once and reused for subsequent text edits.
- Before loading new content, the existing Quill instance is properly destroyed (if the Quill API supports it) or its root content is replaced.
- The `destroyQuill()` function properly cleans up event listeners and DOM modifications made by Quill.
- No "Quill is already initialized" errors in the console.

**Technical context:**
- Currently, `initQuill()` calls `new Quill(editorDiv, ...)` every time the user clicks "Edit Text". Quill does not have a built-in `destroy()` method.
- Fix approach: Before creating a new Quill instance, remove the Quill-generated DOM (the `.ql-editor`, `.ql-clipboard`, etc.) from the container and reset `innerHTML`, then create a fresh instance. Alternatively, keep a single instance and just update its content via `quill.root.innerHTML = element.innerHTML`.

**Constraints:**
- Must not break the toolbar binding (`#quill-toolbar` must remain connected).

**Non-functional requirements:**
- Memory usage should not grow with repeated edit/save cycles (verify with DevTools memory snapshot).

---

#### Issue 3.1.3: Clean up the download/export logic

**User need:** As a course designer, I want the downloaded HTML file to be clean and correct, with media paths pointing to the `Media/` folder.

**Acceptance criteria:**
- The download logic produces a valid HTML file with:
  - Original `<head>` content preserved (scripts, styles, meta tags).
  - Edited `<body>` content from the iframe.
  - All `data-file-name` media elements converted to `Media/{filename}` src paths.
  - Editor-injected styles (highlight classes, clearfix) included as a `<style>` block.
  - No editor artifacts (highlight classes, base tags) in the output.
- The "Important Next Steps" instruction box about the `Media/` folder is shown proactively when the file is first loaded, not only after media is added.

**Technical context:**
- Currently, the download handler re-parses `originalHtmlContent`, swaps in the edited body, strips scripts, re-adds original scripts, and appends media styles. This is fragile.
- Improved approach: Clone the iframe's document, strip editor artifacts, serialize with `XMLSerializer`.

**Constraints:**
- Output file must be valid HTML5 (pass W3C validator with no errors).
- Must preserve the original file's `<script>` tags in their original order.

**Non-functional requirements:**
- Download filename follows the pattern `{original-name}-edited.html`.
- If no file was uploaded, the download button is disabled.

---

## Phase 4: Tool Migration (Multi-Module Course Builder)

### Feature 4.1: Course Builder Migration

#### Issue 4.1.1: Migrate Course Builder HTML/JS into `#view-builder`

**User need:** As a course designer, I want to combine multiple HTML modules into a single navigable course from within the unified app.

**Acceptance criteria:**
- The Course Builder UI (file upload area, file list with drag-and-drop, course options sidebar, generate button) renders inside `#view-builder`.
- All existing functionality works: file upload, drag-and-drop reordering, per-module options (back/next/gate/auto-advance), global options (nav menu, global next/back, completion screen), and index.html generation.
- The dead JSZip `<script>` import that was only in the Course Builder is removed (JSZip is still loaded for the SCORM Packager).
- Uses `GCB.downloadBlob()` for the generated file download.
- Uses `GCB.notify()` for status messages.
- Element IDs are prefixed with `cb-` (e.g., `cb-file-upload`, `cb-generate-btn`).
- JS is wrapped in an IIFE.

**Technical context:**
- The Course Builder has an internal sidebar for course options. This is a tool-specific sidebar, not the app's main navigation sidebar. It should render inside the `#view-builder` container as a flex child.
- The `createIndexHtml()` function generates a complete HTML document as a string. This must be preserved exactly as-is (it produces the learner-facing course player).
- Drag-and-drop uses native HTML5 drag events, not a library.

**Constraints:**
- The generated `index.html` output must be identical to what the standalone tool produces.
- Must handle up to 50 module files without performance degradation.
- The file list re-render on drag-drop must complete in < 100ms.

**Non-functional requirements:**
- Drag-and-drop must have visual feedback (opacity change on dragged item, scale on drop target).
- File upload area must support both click-to-upload and drag-and-drop of files.

---

#### Issue 4.1.2: Remove dead JSZip dependency from Course Builder

**User need:** As a developer, I want to remove unused code to reduce confusion and maintenance burden.

**Acceptance criteria:**
- The Course Builder's IIFE does not reference `JSZip` anywhere.
- The comment "JSZip is no longer used but the script tag is kept for simplicity, can be removed" is gone.
- JSZip remains in the `<head>` CDN imports because the SCORM Packager still needs it.
- No runtime errors when using the Course Builder.

**Technical context:**
- In the original `Multi-Module Course Builder v5.html`, line 8-9 has the JSZip import with a comment noting it's unused. During migration, simply don't port any JSZip references into the builder IIFE.

**Constraints:**
- None.

**Non-functional requirements:**
- Verify with a text search that "JSZip" does not appear in the builder IIFE.

---

## Phase 5: Tool Migration (Course Reviewer)

The Reviewer is the most architecturally complex tool (iframe injection, postMessage communication, screenshot capture, localStorage persistence, PDF export). It gets its own phase.

### Feature 5.1: Course Reviewer Core Migration

#### Issue 5.1.1: Migrate Course Reviewer HTML/JS into `#view-reviewer`

**User need:** As a course reviewer, I want to annotate eLearning modules with comments and export feedback from within the unified app.

**Acceptance criteria:**
- The Reviewer UI (upload screen, iframe, comment prompt, comment editor modal, confirm-close modal, header controls with view/edit toggle, save, and submit buttons) renders inside `#view-reviewer`.
- All existing functionality works: file upload, iframe rendering, view/edit mode toggle, element selection, comment creation/editing, screenshot capture, save to localStorage, and export as annotated HTML.
- Uses `GCB.notify()` for save confirmation instead of swapping button text.
- Uses `GCB.downloadBlob()` for the export download.
- Element IDs are prefixed with `rv-` (e.g., `rv-content-frame`, `rv-mode-toggle`).
- JS is wrapped in an IIFE.

**Technical context:**
- The Reviewer injects a script into the iframe via `iframeDoc.body.appendChild(script)`. This injected script communicates with the parent via `postMessage`. This architecture must be preserved.
- The `positionModal()` function calculates positions relative to the iframe's bounding rect. In the unified app, the iframe is inside `#view-reviewer` which is inside the main content area (offset by the sidebar width). Coordinate calculations must account for this.
- `html2canvas` is called on elements inside the iframe for screenshots.

**Constraints:**
- The Reviewer's iframe must fill the available height of `#view-reviewer` (not the full viewport, since the app shell header and sidebar consume space).
- Comment modals must stay within the visible viewport even when the iframe is scrolled.

**Non-functional requirements:**
- Switching away from the Reviewer and back must preserve the loaded course and all comments.
- The `postMessage` listener must filter by origin/source to avoid processing messages from other iframes (e.g., the HTML Editor's iframe).

---

#### Issue 5.1.2: Replace deprecated `document.execCommand` in comment editor

**User need:** As a course reviewer, I want the bold/italic/underline formatting buttons to work reliably in all browsers, now and in the future.

**Acceptance criteria:**
- The comment editor's B/I/U buttons apply formatting without using `document.execCommand`.
- Formatting works in Chrome, Edge, and Firefox.
- Existing formatted comments (created with the old tool) display correctly.

**Technical context:**
- `document.execCommand('bold')` etc. is deprecated and may be removed from browsers.
- Replacement approach: Use `window.getSelection()` and `document.createRange()` to wrap selected text in `<strong>`, `<em>`, or `<u>` tags. Alternatively, use the `contenteditable` div's `inputType` from `beforeinput` events.
- The comment editor is a `contenteditable` div, not a `<textarea>`, so rich formatting is already supported in the DOM.

**Constraints:**
- Must handle edge cases: no selection, cursor at start/end, partial word selection, toggling format off.

**Non-functional requirements:**
- The formatting buttons must visually indicate the active state when the cursor is inside formatted text.

---

#### Issue 5.1.3: Refactor the export/`performExport` function

**User need:** As a developer, I need the export logic to be maintainable and not a fragile nest of escaped template literals.

**Acceptance criteria:**
- The `performExport()` function builds the exported HTML using DOM APIs (createElement, appendChild) instead of string concatenation with escaped script tags.
- The exported HTML is functionally identical to the current output: comment bubbles, click-to-view modal, PDF download button.
- The exported file passes basic HTML validation.

**Technical context:**
- Currently, `performExport()` builds a massive string with `\`...\`` containing nested `\`...\`` and `<\/script>` escape sequences. This is error-prone.
- Improved approach: Use `DOMParser` to parse `appState.htmlContent`, create the style/script elements via DOM APIs, serialize with `XMLSerializer`, then create the blob.

**Constraints:**
- The exported file must work standalone (no dependency on the unified app).
- Comments data is embedded as a JSON literal inside a `<script>` tag in the exported file.

**Non-functional requirements:**
- If there are 0 comments, the export should still work (produces the original HTML unchanged, or with an empty comments array).

---

#### Issue 5.1.4: Add localStorage size warning for screenshot storage

**User need:** As a course reviewer, I want to be warned before I lose my work because localStorage is full.

**Acceptance criteria:**
- Before saving to localStorage, the app estimates the size of the data to be stored.
- If the data exceeds 4MB (leaving ~1MB headroom in the typical 5MB localStorage limit), a warning notification appears: "Your review session is getting large due to screenshots. Consider exporting your work soon."
- If the save fails (quota exceeded), an error notification appears with a clear message.
- Screenshots are compressed to JPEG quality 0.5 (down from 0.8) to reduce size.

**Technical context:**
- `localStorage.setItem()` throws a `QuotaExceededError` when the limit is reached.
- Data size estimation: `new Blob([JSON.stringify(data)]).size`.
- Screenshots are base64-encoded data URLs stored in the `comments` array.

**Constraints:**
- The size check must not add noticeable latency to the save operation (< 50ms).
- Reducing JPEG quality from 0.8 to 0.5 must still produce legible screenshots.

**Non-functional requirements:**
- The warning must be dismissible and not block the save operation.
- Error handling: wrap `localStorage.setItem` in try/catch.

---

## Phase 6: Getting Started / Workflow Tab

### Feature 6.1: Interactive Workflow Guide

#### Issue 6.1.1: Create the Getting Started view with step-by-step workflow

**User need:** As a new user, I want to understand the end-to-end process for creating a course without reading a separate PDF document.

**Acceptance criteria:**
- The `#view-workflow` view displays a numbered, step-by-step guide covering:
  1. Build your prompt (link opens Prompt Wizard view).
  2. Paste into Gemini and iterate.
  3. Save the code as an HTML file.
  4. (Optional) Add media with the HTML Editor (link opens HTML Editor view).
  5. (Optional) Combine modules with the Course Builder (link opens Course Builder view).
  6. Package for LMS with the SCORM Packager (link opens SCORM Packager view).
  7. (Optional) Get feedback with the Course Reviewer (link opens Course Reviewer view).
- Each step has a brief description (2-3 sentences) and an icon.
- "Link" clicks navigate to the corresponding tool view (using the same nav controller).
- The content is derived from the existing PDF guide ("How to Design and Deploy AI Courses.pdf").

**Technical context:**
- Static HTML content inside `#view-workflow`.
- Links call the navigation controller's `switchView('prompt')` etc.
- No external dependencies.

**Constraints:**
- Content must fit on one scrollable page (no sub-navigation within the guide).
- Must not reproduce the PDF verbatim (summarize and adapt for the in-app context).

**Non-functional requirements:**
- Must support dark mode.
- Must be responsive (readable on mobile).
- Links to tool views must have `role="link"` and be keyboard-navigable.

---

## Phase 7: Polish & QA

### Feature 7.1: Unified Styling and Dark Mode

#### Issue 7.1.1: Extend dark mode to all migrated tool views

**User need:** As a course designer using dark mode, I want all tools to respect my theme preference, not just the shell.

**Acceptance criteria:**
- Every UI element across all 5 tool views responds to the `dark` class on `<html>`.
- Backgrounds, text, borders, inputs, buttons, modals, and status areas all have dark variants.
- No elements appear as bright white rectangles in dark mode.
- No text becomes unreadable (low contrast) in either mode.

**Technical context:**
- Tailwind's `dark:` prefix on utility classes.
- Some tools (SCORM Packager, Course Builder) were originally light-only. These need `dark:bg-*`, `dark:text-*`, `dark:border-*` classes added.

**Constraints:**
- Contrast ratios must meet WCAG AA (4.5:1 for normal text, 3:1 for large text).

**Non-functional requirements:**
- Test in both Chrome and Firefox with dark mode enabled.

---

#### Issue 7.1.2: Replace all inline `onclick` handlers with `addEventListener`

**User need:** As a developer, I want consistent, maintainable event handling across the codebase.

**Acceptance criteria:**
- Zero `onclick="..."` attributes remain in the HTML.
- All event handlers are attached via `addEventListener` in the corresponding tool's IIFE.
- Functionality is unchanged.

**Technical context:**
- The Reviewer has several inline handlers: `onclick="formatText('bold')"`, `onclick="cancelComment()"`, `onclick="submitComment()"`, `onclick="forceCloseComment()"`, `onclick="document.getElementById('confirm-close-modal').classList.add('hidden')"`, and `onclick="document.getElementById('file-upload').click()"`.
- These functions must be accessible within the IIFE scope, so the `addEventListener` calls must be inside the IIFE.

**Constraints:**
- None.

**Non-functional requirements:**
- Verify no broken event handlers by testing every interactive element in each tool.

---

#### Issue 7.1.3: Final cross-tool QA pass

**User need:** As a course designer, I want every tool to work correctly within the unified app, with no regressions from the standalone versions.

**Acceptance criteria:**
- **Prompt Wizard:** Check all 8 options, verify prompt text matches original, copy to clipboard works, custom component appends correctly.
- **HTML Editor:** Upload an HTML file, add an image, edit text with Quill, undo/redo, download edited file, verify media paths are `Media/{filename}`.
- **Course Builder:** Upload 3+ HTML files, reorder via drag-and-drop, toggle global options, generate index.html, verify the output plays correctly in a browser.
- **SCORM Packager:** Enter a title, select a folder with index.html + media, generate package, verify the zip contains `imsmanifest.xml`, `scorm-connector.js`, and the injected script tag in index.html.
- **Course Reviewer:** Upload an HTML file, switch to edit mode, click an element, add a comment, save progress, reload the page (session restores from localStorage), export annotated HTML, verify comment bubbles appear in the exported file.
- **Navigation:** Switch between all 6 views rapidly, verify no state is lost.
- **Dark mode:** Toggle theme, verify all views render correctly.
- **Mobile:** Resize to 375px width, verify sidebar collapses and all tools are usable.

**Technical context:**
- Manual testing checklist. No automated test framework (single HTML file, no build step).

**Constraints:**
- Must pass in Chrome (latest), Edge (latest), and Firefox (latest).

**Non-functional requirements:**
- Console must be free of errors and warnings during the entire QA pass.
- Page load time must be under 3 seconds on a typical connection (CDN resources cached).

---

## Dependency Graph

```
Phase 1 (Foundation)
  ├── 1.1.1 Scaffold
  ├── 1.1.2 Nav Controller (depends on 1.1.1)
  ├── 1.1.3 Dark Mode Toggle (depends on 1.1.1)
  ├── 1.2.1 readFileAsText (depends on 1.1.1)
  ├── 1.2.2 downloadBlob (depends on 1.1.1)
  ├── 1.2.3 showNotification (depends on 1.1.1)
  └── 1.2.4 copyToClipboard (depends on 1.1.1)

Phase 2 (Prompt Wizard + SCORM)
  ├── 2.1.1 Prompt Wizard migration (depends on 1.1.2, 1.2.3, 1.2.4)
  ├── 2.1.2 Prompt config refactor (depends on 2.1.1)
  ├── 2.1.3 Custom component textarea (depends on 2.1.1)
  ├── 2.2.1 SCORM Packager migration (depends on 1.1.2, 1.2.1, 1.2.2, 1.2.3)
  └── 2.2.2 SCORM progress bar (depends on 2.2.1)

Phase 3 (HTML Editor)
  ├── 3.1.1 Editor migration (depends on 1.1.2, 1.2.1, 1.2.2, 1.2.3)
  ├── 3.1.2 Quill fix (depends on 3.1.1)
  └── 3.1.3 Download cleanup (depends on 3.1.1)

Phase 4 (Course Builder)
  ├── 4.1.1 Builder migration (depends on 1.1.2, 1.2.2, 1.2.3)
  └── 4.1.2 Remove dead JSZip ref (depends on 4.1.1)

Phase 5 (Course Reviewer)
  ├── 5.1.1 Reviewer migration (depends on 1.1.2, 1.2.2, 1.2.3)
  ├── 5.1.2 Replace execCommand (depends on 5.1.1)
  ├── 5.1.3 Refactor export (depends on 5.1.1)
  └── 5.1.4 localStorage warning (depends on 5.1.1)

Phase 6 (Workflow Guide)
  └── 6.1.1 Getting Started view (depends on 1.1.2, all Phase 2-5 migrations)

Phase 7 (Polish)
  ├── 7.1.1 Dark mode for all views (depends on all migrations)
  ├── 7.1.2 Replace inline onclick (depends on all migrations)
  └── 7.1.3 Final QA (depends on everything)
```

---

## Summary

| Phase | Issues | Estimated Complexity |
|-------|--------|---------------------|
| 1. Foundation | 7 | Medium |
| 2. Prompt Wizard + SCORM | 5 | Low-Medium |
| 3. HTML Editor | 3 | High |
| 4. Course Builder | 2 | Medium |
| 5. Course Reviewer | 4 | High |
| 6. Workflow Guide | 1 | Low |
| 7. Polish & QA | 3 | Medium |
| **Total** | **25 issues** | |
