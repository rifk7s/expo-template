# Anti-Slop Writing Policy

This folder is the source of truth for writing-style policy in this repository.

## Purpose

- Keep writing natural, concrete, and direct.
- Reduce generic AI-sounding phrasing.
- Provide reusable policy snippets for tool-specific runtime files.

## Files

- `SKILL-lite.en.md`: concise English anti-slop policy for technical output.
- `copilot-snippet.en.md`: ready-to-paste snippet for `.github/copilot-instructions.md`.

## Mapping

- Source: `.agents/policies/anti-slop-writing/*`
- Runtime (VS Code Copilot): `.github/copilot-instructions.md`

## Update Flow

1. Edit policy content here first.
2. Copy the minimal needed snippet into `.github/copilot-instructions.md`.
3. Keep runtime instructions short; keep full context in this folder.
