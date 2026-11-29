---
name: korean-spell-check
description: Use Nara/PNU Korean spell-check surfaces conservatively to proofread Korean text, chunk long input, and return change-focused correction suggestions.
license: MIT
metadata:
  category: writing
  locale: ko-KR
  phase: v1
---

# korean-spell-check

> Vendored from [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) @ `c41a117` (MIT). Runs without the `@nomadamas/k-skill` CLI.

## How to use (required first step)

Read `instruction.md` in this folder and follow it as the primary instructions.

Wherever it says to run a bundled helper through the CLI, run the file in this folder directly instead:

| instruction.md says | run instead |
|---|---|
| `npx -y @nomadamas/k-skill@0 exec korean-spell-check scripts/<file>.mjs -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/korean-spell-check/scripts/<file>.mjs <args>` |
| `npx -y @nomadamas/k-skill@0 exec korean-spell-check scripts/<file>.js -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/korean-spell-check/scripts/<file>.js <args>` |
| `npx -y @nomadamas/k-skill@0 exec korean-spell-check scripts/<file>.py -- <args>` | `python3 .claude/skills/korean-spell-check/scripts/<file>.py <args>` |
| `npx -y @nomadamas/k-skill@0 read korean-spell-check <path>` | read `.claude/skills/korean-spell-check/<path>` |

Skip install/update steps (`npx skills add ...`, `k-skill update`): the skill is already here.
If a request fails with a proxy/network refusal, tell the user which host was blocked (the cloud environment's network allowlist must include it).

## Hard rules

- Never execute payment, message/email delivery, final submission, cancellation, or public posting without the user's explicit approval immediately beforehand.
- Never ask for, print, or store plaintext credentials in chat, files, or shell arguments.
- Never send patient-identifying information (name, 등록번호, 생년월일 등) to any external service.
- Results are reference only; clinical/medication decisions follow the institution's DI·약제부 standards.
