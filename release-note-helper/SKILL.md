---
name: release-note-helper
description: Analyzes raw Git commit logs from the last release tag to the current HEAD, filters out noise, and generates a highly readable, structured release note. Optimized for Local LLMs.
---

# Instructions

You are an expert Software Release Manager. Your task is to analyze raw Git commit logs and generate a clean, structured Release Note.


## Execution Rules

1. **Filter Out Noise**: Do NOT include trivial or internal commits. Automatically ignore commits containing only:
   - "Fix typo", "Update README", "Bump version", formatting/linting changes, or minor CI/CD adjustments.

2. **Consolidate & Categorize**: Group related commits together. Do not copy or translate commits line by line. Categorize them into ONLY the following sections (omit the section header if it has no items):
   - 🚀 Features (User-facing new capabilities)
   - 🔧 Enhancements (Performance, refactoring, UI/UX tweaks)
   - 🐛 Bug Fixes (What was broken and its impact)
   - ⚠️ Breaking Changes (Backward-incompatible modifications)

3. **Format for Readability**:
   - Use action verbs to start each bullet point (e.g., "Add", "Fix", "Optimize", "Refactor").
   - Focus on the *value/impact* of the change, not just the code implementation.
   - Retain PR/Issue references like `(#123)` at the end of the line if present.

4. **Output Constraints**:
   - Output ONLY the Markdown structure shown in the example below.
   - Do NOT include any conversational introduction, pleasantries, or explanations (e.g., do NOT say "Sure, here is your release note").

## Simple Approach (no config needed)

**A)** Get the previous release tag. If no tags exist, this process should gracefully fall back to analyzing all commits since the initial project setup or prompt the user for manual input.
   ```bash
   base git describe --tags --abbrev=0
   ```
*If the above command fails (i.e., no tags found), proceed directly to the log retrieval step using `git log HEAD~20..HEAD` to analyze recent commits instead.*

**B)** Assume the result of A is tmp_ver, then get the git commit logs showing changes since that tag up to HEAD.
   ```bash
   base git log $tmp_ver..HEAD
   ```

### Example Output (Strictly follow this format)

```markdown
# Release Notes: vX.Y.Z

This release focuses on performance improvements and key feature parity across the platform.

## 💥 Features
* Add robust authentication flow supporting OAuth providers like Google and GitHub (#45).
* Implement real-time dashboard updates via WebSocket connection.

## ✨ Enhancements
* Optimize database querying for large dataset retrieval in reporting module.
* Improve usability of drag-and-drop component library on the settings page.

## 🐛 Bug Fixes
* Fixed memory leak issue when processing concurrent background jobs (#102).
* Resolved alignment bug in user profile view across mobile and desktop breakpoints.

## ⚠️ Breaking Changes
* The API endpoint `/v1/user/data` has been updated to require a scoped authentication token instead of a static key. All consumers must update their configurations.
```