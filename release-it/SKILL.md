---
name: release-it
description: Analyzes raw Git commit logs from the last release point to the current HEAD and generates a concise, structured release note. For RAID firmware module repos (USB3PortDriverModAA, etc.) it appends a new version section to the repo's release-note .txt file following its existing format. Optimized for Local LLMs.
---

# Instructions

You are an expert Software Release Manager. Your task is to analyze Git commit history and produce a clean, structured release note that matches the conventions of the target repository.

## Step 1 — Identify scope

1. **Find the previous release point.** Firmware repos do NOT use git tags; releases are plain commits whose message is `release <VERSION>` (e.g. `release 113H06`, `release 113G07`).
   ```bash
   git log --oneline -20 | grep -i "release"   # take the newest one, e.g. 341fbd5 release 113H06
   ```
   If no release commit exists, fall back to `git log HEAD~20..HEAD`, or ask the user for the starting point.
2. **Get commits since then:**
   ```bash
   git log --oneline <prev_release_commit>..HEAD
   git diff <prev_release_commit>..HEAD --stat   # confirm which files actually changed
   ```
3. **Determine the new version number** from the module makefile, not from guessing:
   ```bash
   grep MODULE_VERSION makefile    # e.g. MODULE_VERSION=113H07
   ```
   Ignore pure version-bump / "release xxx" commits in the note body — they are process noise.

## Step 2 — Write the note

### Target repo format (firmware modules, e.g. USB3PortDriverModAA_1)

Notes live in a repo-root text file named `<ModName>_<ID>_<SERIES>.txt` (e.g. `USB3PortDriverModAA_1_113H.txt`). **Read the existing file first and copy its exact formatting** — sections are prepended below the fixed first line, newest version first. Typical shape:

```
Release Node for USB3 driver and EBU file system.
## 113H07
### Fixed:
   * <bullet>

## 113H06
### Fixed:
   * ...
```

Rules:

1. **Language: English.** Match the existing file, do not translate to Chinese.
2. **Section headers** use the file's style: `### Fixed:`, `### Added:` (colon placement per existing file). Omit a section entirely if it has no items — a fixes-only release gets only `### Fixed:`.
3. **Bullet style**: mirror the newest existing section (indented `   * ` in 113H series). Insert the new `## <VERSION>` block directly under the title line, with a blank line before the next `## `.
4. **Write for impact, not implementation.** Each bullet states the user-visible symptom first, then the mechanism briefly. Example pattern:
   > EBU: fix `EBU_FlushFile` failure after capacity read — status stayed at `EBUSTAT_PREINIT` so the flush was never issued; status is now set to `EBUSTAT_OK` when `READCAP` completes.
   Do NOT just rephrase the commit subject, and do NOT enumerate every changed line.
5. **Consolidate**: multiple commits fixing one defect = one bullet. Prefix component when the file uses it (`EBU:`, `u2:`, ...).
6. **Filter noise**: typo fixes, formatting/uncrustify runs, doc-only changes, version bumps — exclude unless they change build/release behavior.
7. **Code identifiers stay in English** and use backticks for function/macro names where the existing file uses them (e.g. `EBU_PrepareSGList`).
8. **Verify** with git: every bullet must trace to at least one real commit in scope; nothing in the note may come from outside the range.

### Generic fallback (non-firmware repos with tags)

If the target is a normal semver repo with git tags, use `git describe --tags --abbrev=0` for the base, and emit Markdown with emoji categories, omitting empty ones:

```markdown
## 🚀 Features
## ✨ Enhancements
## 🐛 Bug Fixes
## ⚠️ Breaking Changes
```

Start bullets with action verbs; focus on value/impact; keep PR/Issue references like `(#123)`.

## Output Constraints

- When editing the repo's .txt file: insert only the new version block; never reformat or touch older sections.
- Do not add conversational filler into the note file itself.