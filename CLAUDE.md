# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Browser-based tool that converts GitHub repositories or local directories into formatted plain text files optimized for LLM prompts. Pure client-side — no build system, no server, no npm dependencies. Hosted on GitHub Pages at repo2txt.simplebasedomain.com.

## Development

No build step. Open `index.html` or `local.html` directly in a browser, or serve with any static file server. Libraries (Tailwind CSS, JSZip, gpt-tokenizer, Lucide Icons) are loaded via CDN or bundled as minified files. There are no tests or linting configured.

## Architecture

**Two-page app with shared utilities:**

- **`index.html` + `js/index.js`** — GitHub repository conversion. Parses GitHub URLs, calls GitHub REST API v3 (references → SHA → recursive tree → file contents), renders interactive file tree, formats output.
- **`local.html` + `js/local.js`** — Local directory/ZIP conversion. Uses File API (`webkitdirectory`) for directories and JSZip for ZIP uploads. Parses `.gitignore` from uploaded content for filtering.
- **`js/utils.js`** — Shared UI logic: directory tree rendering with checkboxes (including indeterminate states), extension filtering, ASCII tree formatting, token counting (cl100k_base via gpt-tokenizer).
- **`js/zip-utils.js`** — ZIP extraction helpers using JSZip. Builds file trees and maps paths to JSZip entries.

**Data flow:** Input source → build tree → display interactive checkbox tree → user selects files → fetch contents → format with ASCII tree index → copy/download.

**Key patterns:**
- ES6 modules with `import/export`
- GitHub token stored in localStorage for private repos / rate limit avoidance
- `pathZipMap` global tracks ZIP entry references for content retrieval
- Gitignore patterns converted to regex for filtering (simplified, not full spec)
- Checkbox state propagates recursively between parent/child nodes
