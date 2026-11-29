# my-skills (구 news)

모바일/클라우드 Claude Code 세션에서 쓰는 개인 스킬 모음.
이 저장소로 세션을 열면 `.claude/skills/` 아래 스킬이 자동으로 로드된다.

## 포함된 스킬

### NomaDamas/k-skill 에서 가져온 것 (MIT, `LICENSE-k-skill`)
CLI(`npx @nomadamas/k-skill`) 없이 동작하도록 `SKILL.md`만 바꿨고, `instruction.md`·`scripts/`는 원본 그대로.

| 스킬 | 용도 | 필요한 호스트 |
|---|---|---|
| `kpic-drug-search` | 약학정보원 약품 검색·상세(효능·용법·주의사항) | `www.health.kr` |
| `mfds-drug-safety` | 식약처 의약품 안전 정보 | `k-skill-proxy.nomadamas.org` |
| `emergency-room-beds` | 주변 응급실·병상 현황 | `www.e-gen.or.kr`, `dw.nemc.or.kr`, `place-api.map.kakao.com` |
| `nhis-care-checkup-search` | 장기요양기관·건강검진기관 | `k-skill-proxy.nomadamas.org` |
| `korean-spell-check` | 한국어 맞춤법 검사 | `nara-speller.co.kr` |
| `korean-law-search` | 법령·조문·판례 (의료법 등) | `k-skill-proxy.nomadamas.org` |
| `korean-holiday-calendar` | 공휴일 | `k-skill-proxy.nomadamas.org` |
| `korea-weather` | 날씨 | `k-skill-proxy.nomadamas.org` |

클라우드 환경의 네트워크 허용 목록에 위 호스트가 있어야 조회가 된다.

## 원본 갱신
k-skill을 새로 받아 해당 폴더의 `instruction.md`, `scripts/`만 덮어쓰면 된다.
