# my-skills

A collection of skills for personal usage

## Installation

###  my coding-agent


## Available Skills

| Skill | Description |
|-------|-------------|
| [release-it](release-it) |  Analyzes raw Git commit logs from the last release point to the current HEAD and generates a concise, structured release note. |
| [codes-reviewer](codes-reviewer) |  Examine the specified file, function or git commit and explain its primary function or purpose. |
| [log-pipeline](log-pipeline) |  自動化執行 Storage 陣列日誌分析工作流. |
| [refactor](refactor) |  Refactor the functions or code snippets provided by the user. |
| [codes-study](codes-study) |  Examine the specified file or function and explain its primary function or purpose. |

## Skill Format

Each skill follows the pi/Claude Code format:

```markdown
---
name: skill-name
description: Short description shown to agent
---

# Instructions

Detailed instructions here...
Helper files available at: {baseDir}/
```

The `{baseDir}` placeholder is replaced with the skill's directory path at runtime.

## Requirements


## License

MIT
