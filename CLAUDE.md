# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a **timed practical assessment** for Search Atlas's "Website Studio" landing page. It is not a typical product codebase — there is no build system, package manager, framework, or test suite. Everything is plain static HTML/CSS/JS in a single file per page, and the assessment is scored on how the candidate uses Claude Code to complete two tasks inside a 20-minute window (mid-level) or longer (senior).

The work happens inside `webdev-assessment-mid/`. The briefs (`candidate-brief-mid.html`, `candidate-brief-senior.html`) describe the tasks; `segment-1/starter-page.html` is the file the candidate edits.

## Running / previewing

There is no dev server. Open the HTML files directly in a browser (e.g. `start webdev-assessment-mid/segment-1/starter-page.html` on Windows). All CSS is inlined in `<style>` blocks and all JS in `<script>` blocks within each HTML file, so a hard refresh after an edit is the entire feedback loop.

## The two tasks (and what they imply about edits)

**Task A — Build the missing "Getting Started" section + fix SEO/heading bugs.**

- The section goes where `<!-- SECTION PLACEHOLDER: Getting Started -->` is in `segment-1/starter-page.html`. The placeholder comment lists the exact CSS classes already defined in the stylesheet (`.steps-grid`, `.step-card`, `.step-card-top`, `.step-num`, `.step-title`, `.step-desc`, `.btn-primary`, plus `.section-heading` / `.section-subheading`). **Reuse these classes — do not invent new ones or add new CSS.** Wrap in `<section class="section"><div class="section-inner">…</div></section>`.
- Use `segment-1/figma-spec-section.html` as the visual reference for content/layout. It is a spec artifact (with its own annotation styling) — do not copy its CSS into the starter page.
- The starter file contains `<!-- BUG N: ... -->` comments that mark the SEO/a11y issues to fix. As of writing: generic `<title>`, missing `<meta name="description">`, two `<h1>`s (hero + "What Is Website Studio?"), heading-level skip from `h2` to `h4` in the FAQ (`.faq-question-text` should be `h3`), and empty/missing `alt` text on content images. Remove the `BUG N` comments once fixed — they exist for the candidate, not as production markers.

**Task B — Embed a HubSpot form + explain GTM tracking.**

- The placeholder is `<div id="hubspot-form-target">` (search for it). A commented-out template of the `hbspt.forms.create({...})` call is at the bottom of the file's `<script>` block. Placeholder `portalId` / `formId` values are explicitly allowed by the brief.
- GTM tracking is explained verbally / in pseudocode — no real tag setup is expected.

## Editing conventions specific to this codebase

- **Single-file pages.** Each HTML file owns its CSS and JS. Do not extract to separate files unless the candidate's brief asks for it.
- **CSS custom properties drive the theme** — colors, spacing, max-width, and section padding all live in `:root` at the top of `starter-page.html`. Match the existing tokens (`--teal`, `--purple-hero`, `--card-bg`, `--section-pad`, etc.) rather than hardcoding values.
- **Existing classes first.** Before writing new CSS for Task A, grep the `<style>` block — the assessment is specifically designed so the needed classes already exist, and adding new ones is a signal the candidate didn't read the placeholder comment.
- **Don't reformat unrelated code.** The brief rewards focused, narrated changes; sweeping reformats make the diff hard to read for the interviewer.

## Submission flow (from the brief)

The candidate is expected to push this folder to a public repo named `webdev-assessment-firstname-lastname` on GitHub or GitLab and send the link plus a screen recording to the recruiter. The repo at the top level is already a git repo; `webdev-assessment-mid/` is a nested git repo (note the inner `.git/`), which is worth flagging to the user if they try to push from the outer folder.
