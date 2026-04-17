# AGENTS.md

This repository is an Expo Router app. AI agents working here should use the project skills in `.agents/skills/` and the matching links in `.claude/skills/` when the task matches the skill domain.

## How To Use Skills

- Read the relevant `SKILL.md` before making changes when the task touches that area.
- Prefer the smallest applicable skill instead of broad repo-wide assumptions.
- The `skills-lock.json` file tracks the installed skill set.

## Project Layout

- App routes live in `src/app/`.
- Shared UI and utilities live in `src/components/`, `src/hooks/`, and `src/constants/`.
- Keep route files focused on routing and screen composition.
- Preserve the existing Expo Router structure unless the task explicitly requires a refactor.

## Common Commands

- `npm run start` or `npx expo start` to run the app.
- `npm run android`, `npm run ios`, or `npm run web` to open a target platform.
- `npm run lint` to check code quality.
- `npm run reset-project` to regenerate the starter app structure.

## Editing Rules

- Make focused changes only; avoid unrelated refactors.
- Keep TypeScript and Expo Router conventions consistent with the existing code.
- Do not remove files outside the requested scope.
- If a task is clearly covered by a skill, follow that skill’s guidance first.
