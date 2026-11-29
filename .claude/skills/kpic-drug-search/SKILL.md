---
name: kpic-drug-search
description: 약학정보원(KPIC) 공개 정보에서 의약품 이름을 검색하고 약품 코드로 효능, 용법, 주의사항 등 상세 원문을 조회하는 읽기 전용 스킬입니다.
license: MIT
metadata:
  category: public-health
  locale: ko-KR
  source: https://github.com/antegral/kpic-mcp
---

# kpic-drug-search

> Vendored from [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) @ `c41a117` (MIT). Runs without the `@nomadamas/k-skill` CLI.

## How to use (required first step)

Read `instruction.md` in this folder and follow it as the primary instructions.

Wherever it says to run a bundled helper through the CLI, run the file in this folder directly instead:

| instruction.md says | run instead |
|---|---|
| `npx -y @nomadamas/k-skill@0 exec kpic-drug-search scripts/<file>.mjs -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/kpic-drug-search/scripts/<file>.mjs <args>` |
| `npx -y @nomadamas/k-skill@0 exec kpic-drug-search scripts/<file>.js -- <args>` | `NODE_USE_ENV_PROXY=1 node .claude/skills/kpic-drug-search/scripts/<file>.js <args>` |
| `npx -y @nomadamas/k-skill@0 exec kpic-drug-search scripts/<file>.py -- <args>` | `python3 .claude/skills/kpic-drug-search/scripts/<file>.py <args>` |
| `npx -y @nomadamas/k-skill@0 read kpic-drug-search <path>` | read `.claude/skills/kpic-drug-search/<path>` |

Skip install/update steps (`npx skills add ...`, `k-skill update`): the skill is already here.
If a request fails with a proxy/network refusal, tell the user which host was blocked (the cloud environment's network allowlist must include it).

## Hard rules

- Never execute payment, message/email delivery, final submission, cancellation, or public posting without the user's explicit approval immediately beforehand.
- Never ask for, print, or store plaintext credentials in chat, files, or shell arguments.
- Never send patient-identifying information (name, 등록번호, 생년월일 등) to any external service.
- Results are reference only; clinical/medication decisions follow the institution's DI·약제부 standards.
