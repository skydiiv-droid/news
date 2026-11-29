---
name: emergency-room-beds
description: Use when the user asks for nearby Korean emergency rooms, 응급실, ER, or emergency bed/병상 status near a location. Ask for the user's current location first unless a location was already provided.
license: MIT
metadata:
  category: health
  locale: ko-KR
  phase: v1
---

# emergency-room-beds

> Vendored from [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) @ `c41a117` (MIT). Runs without the `@nomadamas/k-skill` CLI.

## How to use (required first step)

Read `instruction.md` in this folder and follow it as the primary instructions.

Wherever it says to run a bundled helper through the CLI, run the file in this folder directly instead:

| instruction.md says | run instead |
|---|---|
| `npx -y @nomadamas/k-skill@0 exec emergency-room-beds scripts/<file>.mjs -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/emergency-room-beds/scripts/<file>.mjs <args>` |
| `npx -y @nomadamas/k-skill@0 exec emergency-room-beds scripts/<file>.js -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/emergency-room-beds/scripts/<file>.js <args>` |
| `npx -y @nomadamas/k-skill@0 exec emergency-room-beds scripts/<file>.py -- <args>` | `python3 .claude/skills/emergency-room-beds/scripts/<file>.py <args>` |
| `npx -y @nomadamas/k-skill@0 read emergency-room-beds <path>` | read `.claude/skills/emergency-room-beds/<path>` |

Skip install/update steps (`npx skills add ...`, `k-skill update`): the skill is already here.
If a request fails with a proxy/network refusal, tell the user which host was blocked (the cloud environment's network allowlist must include it).

## Hard rules

- Never execute payment, message/email delivery, final submission, cancellation, or public posting without the user's explicit approval immediately beforehand.
- Never ask for, print, or store plaintext credentials in chat, files, or shell arguments.
- Never send patient-identifying information (name, 등록번호, 생년월일 등) to any external service.
- Results are reference only; clinical/medication decisions follow the institution's DI·약제부 standards.
