---
name: korean-holiday-calendar
description: 한국천문연구원 특일 정보 API를 k-skill-proxy 경유로 호출해 공휴일·국경일·기념일·24절기·잡절을 조회한다. 조회 전용.
license: MIT
metadata:
  category: utility
  locale: ko-KR
  phase: v1
---

# korean-holiday-calendar

> Vendored from [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) @ `c41a117` (MIT). Runs without the `@nomadamas/k-skill` CLI.

## How to use (required first step)

Read `instruction.md` in this folder and follow it as the primary instructions.

Wherever it says to run a bundled helper through the CLI, run the file in this folder directly instead:

| instruction.md says | run instead |
|---|---|
| `npx -y @nomadamas/k-skill@0 exec korean-holiday-calendar scripts/<file>.mjs -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/korean-holiday-calendar/scripts/<file>.mjs <args>` |
| `npx -y @nomadamas/k-skill@0 exec korean-holiday-calendar scripts/<file>.js -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/korean-holiday-calendar/scripts/<file>.js <args>` |
| `npx -y @nomadamas/k-skill@0 exec korean-holiday-calendar scripts/<file>.py -- <args>` | `python3 .claude/skills/korean-holiday-calendar/scripts/<file>.py <args>` |
| `npx -y @nomadamas/k-skill@0 read korean-holiday-calendar <path>` | read `.claude/skills/korean-holiday-calendar/<path>` |

Skip install/update steps (`npx skills add ...`, `k-skill update`): the skill is already here.
If a request fails with a proxy/network refusal, tell the user which host was blocked (the cloud environment's network allowlist must include it).

## Hard rules

- Never execute payment, message/email delivery, final submission, cancellation, or public posting without the user's explicit approval immediately beforehand.
- Never ask for, print, or store plaintext credentials in chat, files, or shell arguments.
- Never send patient-identifying information (name, 등록번호, 생년월일 등) to any external service.
- Results are reference only; clinical/medication decisions follow the institution's DI·약제부 standards.
