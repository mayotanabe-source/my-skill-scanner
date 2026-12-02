---
name: skill-scanner
description: Scan an agent skill, plugin, or GitHub repository for security risks (prompt injection, data exfiltration, dangerous scripts) using Cisco AI Defense skill-scanner. Use when the user asks to check whether a skill, plugin, or marketplace is safe before installing it.
---

# Skill Scanner

Runs the open-source [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) CLI.

## Steps

1. Make sure the CLI is available (needs Python 3.10+):
   ```bash
   skill-scanner --version || pip install cisco-ai-skill-scanner
   ```
2. Pick the command for the target:
   - Local skill folder: `skill-scanner scan <path>`
   - Folder with many skills: `skill-scanner scan-all <path> --recursive`
   - GitHub repository: `skill-scanner scan-repo <owner/repo>`
   - Claude Code commands or flat markdown skills: add `--lenient`
3. Only add `--use-llm` if the user asks for it and an LLM API key is configured.
4. Report the findings to the user in plain language, highest severity first, and say clearly whether anything is HIGH or CRITICAL.
   A clean result does not prove the skill is safe; say so.
