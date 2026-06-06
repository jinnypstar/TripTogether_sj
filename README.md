# TripTogether ✈️

여행 커뮤니티 · AI 플래너 통합 플랫폼 — 6인 팀 프로젝트 (2026.04 ~ 2026.05, 857 commits)

여행 코스를 짜고, 후기·팁·사진을 공유하고, AI 챗봇/어시스턴트로 여행 계획을
보조받는 웹 서비스. 사용자 서비스 + 관리자/슈퍼관리자 백오피스로 구성.

> **포트폴리오 미러 공지** — 원본은 팀 private 저장소입니다. 전체 커밋 히스토리를
> 보존한 채 `git filter-repo`로 API 키·DB 접속정보 33종을 전 커밋에서 제거했고
> (잔존 0건 검증). 본 저장소의 설정 파일에는 유효한 자격증명이 포함되어 있지 않습니다.
> 팀 공용 README 원본은 [docs/README-team.md](docs/README-team.md)에 있습니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| Backend | Spring Boot 4.x · Java 21 · MyBatis · Maven(WAR) |
| Frontend | JSP/JSTL · jQuery · Summernote · Chart.js |
| Database | MySQL 8 (AWS EC2) |
| AI | OpenAI GPT(플래너) · Google Gemini(챗봇) · Claude(문의 답변 초안) · Perspective(독성 감지) |
| External | Cloudinary · Toss Payments · 카카오/네이버/구글 OAuth · Google Maps · SMTP |
| 기반 | SSE 실시간 알림 · i18n 4개 언어(ko/en/ja/zh) · jsoup XSS sanitize · AOP 권한 체크 |

## 도메인 구성 (22개 모듈)

```
community  inquiry  report  moderation   ← 커뮤니티/신고/문의 (담당)
common(챗봇·알림·헤더/푸터)  assistant  ai  ← AI 기능
admin  superAdmin                        ← 백오피스
auth  myPage  explore  courses  detail  travelPackage
shop  reward  flight  home  cloudinary  perspective  config
```

## 나의 역할 — 304 commits

> 표기 원칙: 기획(요구사항 정의)과 설계·구현을 분리해 기록합니다.
> 모든 항목은 커밋 히스토리로 검증 가능합니다 (`git log --author=Victor`).

| 영역 | 기획 | 설계·구현 |
|---|---|---|
| **커뮤니티** 게시판 전체 (4유형·태그·댓글·이미지) | 본인 | 본인 |
| **신고 시스템** (Human-in-the-Loop 모더레이션) | 본인 | 본인 |
| **문의** 1:1 게시판 + AI 답변 초안 | 본인 | 본인 |
| **AI 모더레이션 파이프라인** (Perspective→BLUR) | 본인 | 본인 |
| **SSE 실시간 알림** (발송 연동 포함) | 지도강사 제안 → 본인 구체화 | 본인 |
| **다크모드** (사이트+어드민 전 모듈) | 본인 | 본인 |
| **모바일 반응형 표준화** (브레이크포인트 문서화+전 모듈) | 본인 | 본인 |
| **광고 캠페인** (스키마→어드민 CRUD→노출/클릭 트래킹) | 본인 | 본인 |
| **AI 챗봇** 고도화 + 챗봇/AI도우미 관리자 | 팀장 | 본인 |
| **어드민 재무(지갑) 관리** (충전한도·환불·적립률 정책) | 본인 (담당 공백 자발 보완) | 본인 |
| **슈퍼관리자** (권한체계·조직도·급여/통계) | 팀장(DB·초안) → 본인 구체화 | 본인 |
| **마이페이지** 최근 조회 내역 | 팀장 | 본인 |
| **ADR 14편** · JUnit 테스트 · 기여 문서 | 본인 | 본인 |

## 구현 하이라이트

### 커뮤니티 + AI 모더레이션
- Summernote WYSIWYG + Cloudinary 인라인 이미지 업로드, 본문 이미지로 대표/갤러리 자동 구성
- **jsoup Safelist 서버측 XSS 정화** (ADR-0005) — 클라이언트 escape에 의존하지 않음
- Perspective API **비동기 독성 감지 → BLUR 처리** 풀스택 파이프라인 (ADR-0010), AI 감지 콘텐츠는 SYSTEM 봇이 자동 신고 등록
- 카운터 캐시(like/comment/report) + **일일 reconcile 스케줄러**로 정합성 안전망 (ADR-0006)
- 인라인 이미지 **orphan 정리 스케줄러** — 본문 HTML 파싱으로 사용 중 이미지 추적

### 신고 — Human-in-the-Loop 설계
- 자동 제재는 BLUR까지, 삭제/차단은 어드민 수동 결정 (ADR-0001 — false positive 비용 고려)
- 중복 신고 **3중 방어**: DB UNIQUE + 사전 SELECT + CANCELLED 재활성화 (ADR-0004, 동시성 커버)
- 누적 BLUR 임계값 동적 조절, 처리 결과 신고자 알림

### AI 챗봇 (기획: 팀장 / 구현: 본인)
- ChatGPT 스타일 UI(대화 목록·드래그앤드롭 정렬), Gemini 기반 엔진 전면 교체
- **1차 LLM 의도 분류** → 부적절 입력은 본 호출 생략, 단순 네비게이션은 **fast-path로 LLM 우회** (비용·지연 절감)
- 실데이터 프롬프트 주입 (여행지/패키지/코스/공개 게시글 후보) + URL 화이트리스트 검증
- 등급별 쿼터(주기·리셋 시각 정책화) + 대화 삭제 시 쿼터 환급, 비로그인은 IP 기준
- **링크 클릭 로깅 인프라** (테이블+API+beacon) → 어드민에서 URL별 클릭 집계·클릭자 역추적

### SSE 실시간 알림
- EventSource 클라이언트 + 토스트 UI, 장시간 커넥션 대비 Tomcat 스레드 설정 조정
- 차단/해제/삭제/BLUR 등 모더레이션 이벤트를 당사자에게 실시간 발송

### 백오피스 (어드민 / 슈퍼관리자)
- 재무 관리자 페이지: 사용자단 재무는 타 팀원 담당, 관리자단 공백을 발견하고
  read-only MVP → 충전한도(AOP, 기존 결제 코드 무수정) → 토스 cancel 환불 + audit 로그
  → 적립률 정책 → 권한 세분화(FINANCE_OPERATOR/FINANCE_POLICY_ADMIN) 순으로
  이틀간 단계적 자발 구축 (이후 팀장이 UX 정리 참여)
- 슈퍼관리자: 권한 그룹/템플릿 체계 재편, 조직도 트리 UI, 급여/역량 엑셀 업로드, Chart.js 대시보드
- 광고: 캠페인 CRUD, 노출 트래킹, 링크 타입별 내부 컨텐츠 매핑(게시글/여행지/코스)

### 품질·문서
- **ADR 14편** (MADR 표준) — 설계 결정과 근거 기록: [docs/adr/](docs/adr/),
  "코드만 보면 결함으로 오인되는 정책" FAQ 포함: [docs/contributors/victor.md](docs/contributors/victor.md)
- JUnit Service 단위 테스트 (ADR 검증 전략, Phase 1~3)
- Spring Boot 4 / Security 7 호환 마이그레이션, Jackson 3 호환, JDBC 타임존 세션 강제

## 실행

```bash
# src/main/resources/application.properties 의 REMOVED 항목에 본인 키 입력 후
./mvnw spring-boot:run    # http://localhost:8080/TripTogether
```

## 보안 처리 내역

`git filter-repo --replace-text`로 OAuth(카카오/네이버/구글)·OpenAI·Anthropic·
Google API 4종·Cloudinary·Toss·SMTP·DB 접속정보 등 33종을 857개 전 커밋에서
치환했으며, 전 히스토리 grep으로 잔존 0건을 검증했습니다.