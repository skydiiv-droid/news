---
name: korea-weather
description: 한국 날씨를 기상청 단기예보 조회서비스(초단기예보·초단기실황 포함)와 프록시 경유로 조회해 요약한다.
license: MIT
metadata:
  category: weather
  locale: ko-KR
  phase: v1
---

# korea-weather

> Vendored from [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) @ `c41a117` (MIT). Runs without the `@nomadamas/k-skill` CLI.

## How to use (required first step)

Read `instruction.md` in this folder and follow it as the primary instructions.

Wherever it says to run a bundled helper through the CLI, run the file in this folder directly instead:

| instruction.md says | run instead |
|---|---|
| `npx -y @nomadamas/k-skill@0 exec korea-weather scripts/<file>.mjs -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/korea-weather/scripts/<file>.mjs <args>` |
| `npx -y @nomadamas/k-skill@0 exec korea-weather scripts/<file>.js -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/korea-weather/scripts/<file>.js <args>` |
| `npx -y @nomadamas/k-skill@0 exec korea-weather scripts/<file>.py -- <args>` | `python3 .claude/skills/korea-weather/scripts/<file>.py <args>` |
| `npx -y @nomadamas/k-skill@0 read korea-weather <path>` | read `.claude/skills/korea-weather/<path>` |

Skip install/update steps (`npx skills add ...`, `k-skill update`): the skill is already here.
If a request fails with a proxy/network refusal, tell the user which host was blocked (the cloud environment's network allowlist must include it).

## Hard rules

- Never execute payment, message/email delivery, final submission, cancellation, or public posting without the user's explicit approval immediately beforehand.
- Never ask for, print, or store plaintext credentials in chat, files, or shell arguments.
- Never send patient-identifying information (name, 등록번호, 생년월일 등) to any external service.
- Results are reference only; clinical/medication decisions follow the institution's DI·약제부 standards.
