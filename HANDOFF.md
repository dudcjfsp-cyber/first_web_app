# 구현 진행 핸드오프 (다음 세션용)

## 목적
이 문서는 설계 완료 이후 구현 착수 준비까지 반영된 상태를 다음 세션에 전달하기 위한 문서입니다.

## 현재 상태 요약 (2026-02-14 기준)
- 설계 작업 1~12 완료 (`docs/05` ~ `docs/16`)
- 구현 브랜치 생성 완료: `feature/task-13-auth-rbac-impl`
- 초기 개발 환경 세팅 완료:
  - `package.json`, `package-lock.json` 생성
  - 런타임/개발/테스트 라이브러리 설치 완료
  - Playwright Chromium 설치 완료
  - `.env.example` 생성
  - `.gitignore` 설정 (`.env`, 개인 민감정보 파일 제외)
- 개인 참고용 민감정보 가이드 파일:
  - `SENSITIVE_VALUES_PRIVATE.txt` (git ignore 처리됨)

## 브랜치/커밋 기준
- 작업 브랜치: `feature/task-13-auth-rbac-impl`
- 구현 시작 베이스 커밋: `5629647`
- 이후 작업은 위 브랜치 HEAD 기준으로 이어서 진행

## 다음 작업 계획 (구현 단계)
1. 백엔드 인증/인가 구현: Google OAuth, `user_id` 세션, RBAC 미들웨어
2. 입력 파서/검증 구현: 형식/정수/trim 규칙 + 오류 코드/메시지
3. 시트 연동 구현: `TEMPLATE/MASTER/업체시트` 운영 규칙, 헤더 순서 강제
4. CRUD 구현: `record_id` 기반 저장/수정/삭제, 소유권/관리자 권한 체크
5. 동기화/재시도 구현: 1초 목표, 백오프 재시도(0.5/1/2초), 실패 알림
6. 프론트 UI 구현: 채팅 입력, 메시지 하단 정렬, 알림, 관리자 역할 변경 화면
7. 테스트 구현: T1~T13 단위/통합/E2E 검증 후 머지

## 고정 규칙 (반드시 유지)
- 기능 브랜치에서 작업
- 시트 헤더 최종 순서: `업체명, 제품명, 갯수, 입력날짜, 담당자, record_id`
- `record_id`는 서버 생성(UUID v4)
- 동기화 목표: 정상 상태에서 1초 이내 반영
- 충돌 정책: `Last-Write-Wins`
- 구현 시 설계 문서 기준 우선 적용

## 새 세션에서 먼저 읽을 파일
1. `HANDOFF.md`
2. `README.MD`
3. `docs/05_요구사항_확정서.md`
4. `docs/06_아키텍처_설계서.md`
5. `docs/07_인증_인가_설계서.md`
6. `docs/08_입력_파서_검증_설계서.md`
7. `docs/09_데이터_모델_설계서.md`
8. `docs/10_시트_운영_규칙_설계서.md`
9. `docs/11_저장_수정_삭제_처리_설계서.md`
10. `docs/12_동기화_충돌_정책_설계서.md`
11. `docs/13_예외_처리_설계서.md`
12. `docs/14_UI_UX_설계서.md`
13. `docs/15_테스트_설계서.md`
14. `docs/16_운영_기준_설계서.md`

## 재시작 명령 가이드
- 같은 PC:
  - `git switch feature/task-13-auth-rbac-impl`
- 다른 PC:
  - `git clone <repo-url>`
  - `git switch feature/task-13-auth-rbac-impl`
  - `npm.cmd install`
  - `.env.example` 기반으로 `.env` 재작성

## 다음 세션 첫 지시 예시
`HANDOFF.md와 docs/05~docs/16 읽고, feature/task-13-auth-rbac-impl 브랜치(커밋 5629647 기준)에서 구현 이어서 진행해줘.`
