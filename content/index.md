# James 지식 위키 (Drive 단일 소스)

JS리얼테크 AI 비서 James의 작업/팀/시스템 지식 베이스.
**저장소: Google Drive (`내 드라이브/James/`) — `js_james@jsrealtech23.com` 단독.**

> 결정: 2026-05-16 Will "그냥 구글 드라이브로 할까?" → "응".
> MCP wiki와 Quartz 폐기, Drive를 단일 소스로.
> 폰·맥·웹 어디서나 열림. 검색/버전/백업 Drive 네이티브.

## 인덱스

### 사람
- [팀](topics/팀.md) — JS리얼테크 Team 그룹챗 인물 카탈로그, 호칭 룰
- [Will (호현님)](topics/USER.md) — 본 사용자 컨텍스트

### 프로젝트
- [마장동 781-2 개발사업](topics/마장동781-2.md) — A/B/C 시나리오, 즉시 착수 항목, 분기점
- [옥소폴리틱스 파트너십](topics/옥소파트너십.md) — 3개월 과업 (2026-05-16 ~ 08-15)
- [JS리얼테크](topics/JS리얼테크.md) — 회사 컨텍스트

### 시스템
- [운영 원칙 14개](system/운영원칙.md) — P1~P14 (소스: `~/.openclaw-james/PRINCIPLES.md`)
- [운영 로그](system/운영로그.md) — Config, credentials, 사고 로그
- [정보 아키텍처](system/정보아키텍처.md) — 위키/원천/시스템/메모리 계층
- [Google 인프라](system/google_setup.md) — Drive Desktop 마운트, OAuth 미사용

### 일지
- [2026-05-15 (Fri)](journal/2026-05-15.md) — 첫날, 마장동 보고서, 옥소 계약, 23h 실종 트리거
- [2026-05-16 (Sat)](journal/2026-05-16.md) — 복구, 마이그레이션, MCP→Drive 단일화

### 결정 대기
- [미해결 항목](미해결.md) — Will 결정 대기

## 사용 규칙

1. **단일 소스 = Drive**. MCP wiki 폐기, Quartz 폐기. 편집은 Drive 안에서.
2. **새 사실 추가**: 해당 토픽 .md에 bullet 추가 + 날짜 + 출처(메시지# 또는 파일 경로).
3. **오래된 내용**: `[stale]` 표시, 삭제는 후속 컨펌 후.
4. **인용**: Will이 직접 한 말은 그대로 `> "..."` 인용으로 보존 (톤·뉘앙스 유지).
5. **링크**: 같은 위키 내부는 상대경로 markdown 링크. Drive 원천 자료는 절대경로(공유 드라이브/...).
6. **금기**: 비밀번호/credentials/refresh token은 위키에 절대 쓰지 말 것. `~/.openclaw-james/credentials/`로.

## 회사 위키와의 관계

별개로 `tobl-ai/jsrealtech-wiki` (GitHub private)가 운영됨 — Tobl Lore 게이트웨이가 회사 도메인 지식(people/playbooks/properties/legal) 자동 합성. 본 위키는 **James 운영 메타**에 집중하고, 회사 위키와 PR로 양방향 인용.

## 변경 로그

- 2026-05-16 — v2: Drive 단일화. MCP wiki / Quartz / tailnet 정적서버 폐기.
- 2026-05-16 — v1: MCP wiki 재구축 (마이그레이션 wipe 후, 6개 세션 마이닝).
