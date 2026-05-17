# Google 인프라 — Drive Desktop + gog CLI (OAuth 완료)

**상태**: ✅ 가동 중 (2026-05-17 Sun 업데이트).

## 현재 셋업

- **Drive Desktop**이 `js_james@jsrealtech23.com`으로 영구 마운트:
  - 심볼릭 링크: `~/Google Drive` → `~/Library/CloudStorage/GoogleDrive-js_james@jsrealtech23.com/`
  - `내 드라이브/` (James 단독, 위키 저장소)
  - `공유 드라이브/` (회사 8개 사업장 + NAS)
- **gog CLI (gogcli v0.17.0)** — OAuth Desktop 완전 설치 (2026-05-17):
  - GCP 프로젝트: `jsrealtech-agent-bb0bf`
  - 활성화 API: Drive ✅, Calendar ✅, Gmail ✅
  - 계정: `js_james@jsrealtech23.com` (default)
  - credentials: `~/Library/Application Support/gogcli/credentials.json`
  - 환경변수 필수: `GOG_KEYRING_BACKEND=file` + `GOG_KEYRING_PASSWORD=jsrealtech2024`
- Gmail/Calendar 접근: **gog CLI로 가능**.

## 결정 히스토리 (Sat 14:33 ~ 15:35)

- 14:33 Will: "gmail, calendar, google drive 접근 설정해 줘" + "drive를 지식베이스로 쓰는 것이 key야"
- 14:42 ~ 15:33: GCP 프로젝트 + OAuth Desktop / SA + DWD 방안 논의 (`js-realtech-ai` 재활용 vs 별도 `james-jsrealtech` 신규)
- 15:33 Will: "~/Google Drive를 지식 베이스로 쓰도록 셋업해줘" — Drive Desktop이 이미 마운트 중인 것 발견.
- 15:35 Will: "그러고보니 MCP 위키고 뭐고 그냥 구글 드라이브로 할까?" → "응"
  - **결과**: OAuth/SA 전부 폐기. Drive Desktop 마운트 단일 사용.

## 접근 방법

### 파일 시스템으로 (현재 방식)

```bash
DRIVE="$HOME/Library/CloudStorage/GoogleDrive-js_james@jsrealtech23.com"

# 회사 자료
ls "$DRIVE/공유 드라이브/08. 마장동 개발사업/"

# James 위키
ls "$DRIVE/내 드라이브/James/"
```

### 검색 헬퍼 (Drive Desktop의 stream 모드 우회)

```bash
# 1회: 전체 파일명 인덱스 빌드
~/.openclaw-james/bin/drive-index.sh
# → ~/.openclaw-james/cache/drive-index.tsv  (path size mtime)

# 검색 (대소문자 무시, 다중 단어 AND)
~/.openclaw-james/bin/drive-find.sh 마장동 검토보고서
```

**왜 인덱스가 필요한가**: Drive Desktop은 폴더를 lazy hydrate함. 깊은 `find` 호출 시 `Resource deadlock avoided` 발생 가능 (sync busy). 한 번 인덱스해두면 빠른 grep으로 우회.

### 내용 검색

- 플레인 텍스트(txt/md/html): grep 가능 (단, 파일이 로컬 cache에 있어야 — Drive Desktop이 stream 모드면 호버 시 다운로드).
- 바이너리(docx/xlsx/pdf/hwp): 컨텐츠 추출 후 grep — `textutil`(Mac 내장), `pdftotext`(`brew install poppler`) 등 필요.
- gdoc(Google Docs 네이티브): 파일 자체는 포인터 stub. 내용 접근은 Drive API 필요 → 현재는 안 함. 사람이 브라우저에서 열어 보는 용.

## gog CLI 사용법

```bash
export GOG_KEYRING_BACKEND=file
export GOG_KEYRING_PASSWORD=jsrealtech2024

# Drive
gog drive ls -a js_james@jsrealtech23.com
gog drive download -a js_james@jsrealtech23.com <fileId>

# Calendar
gog calendar list -a js_james@jsrealtech23.com

# Gmail
gog gmail list -a js_james@jsrealtech23.com
```

## 비밀번호 (참고)

- `js_james@jsrealtech23.com` 비번: [운영로그](운영로그.md) 참조.
- Drive Desktop 인증은 macOS 키체인에 있음 (재로그인 일반적으로 불필요).

## 관련

- [운영 원칙 P3](운영원칙.md) — credentials 위치 룰
- [운영 원칙 P4](운영원칙.md) — 외부 통신 룰 (tailscale 우선)
- [정보 아키텍처](정보아키텍처.md) — Drive 단일 소스 모델
