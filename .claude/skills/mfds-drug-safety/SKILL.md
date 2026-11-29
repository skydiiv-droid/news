---
name: mfds-drug-safety
description: 식약처 공공 OpenAPI를 k-skill-proxy 경유로 조회하기 전에 증상·복용상황을 반드시 되묻는 인터뷰형 의약품 안전 체크 스킬.
license: MIT
metadata:
  category: public-health
  locale: ko-KR
  phase: v1
---

# mfds-drug-safety

> Vendored from [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) @ `c41a117` (MIT). Runs without the `@nomadamas/k-skill` CLI.

## How to use (required first step)

Read `instruction.md` in this folder and follow it as the primary instructions.

Wherever it says to run a bundled helper through the CLI, run the file in this folder directly instead:

| instruction.md says | run instead |
|---|---|
| `npx -y @nomadamas/k-skill@0 exec mfds-drug-safety scripts/<file>.mjs -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/mfds-drug-safety/scripts/<file>.mjs <args>` |
| `npx -y @nomadamas/k-skill@0 exec mfds-drug-safety scripts/<file>.js -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/mfds-drug-safety/scripts/<file>.js <args>` |
| `npx -y @nomadamas/k-skill@0 exec mfds-drug-safety scripts/<file>.py -- <args>` | `python3 .claude/skills/mfds-drug-safety/scripts/<file>.py <args>` |
| `npx -y @nomadamas/k-skill@0 read mfds-drug-safety <path>` | read `.claude/skills/mfds-drug-safety/<path>` |

Skip install/update steps (`npx skills add ...`, `k-skill update`): the skill is already here.
If a request fails with a proxy/network refusal, tell the user which host was blocked (the cloud environment's network allowlist must include it).

## Hard rules

- Never execute payment, message/email delivery, final submission, cancellation, or public posting without the user's explicit approval immediately beforehand.
- Never ask for, print, or store plaintext credentials in chat, files, or shell arguments.
- Never send patient-identifying information (name, 등록번호, 생년월일 등) to any external service.
- Results are reference only; clinical/medication decisions follow the institution's DI·약제부 standards.
