# TContext

교사의 교육관, 수업 방식, 학급 맥락과 현실적 제약을 반구조화 인터뷰로 정리해 여러 생성형 AI에서 재사용할 수 있는 Markdown 컨텍스트 문서로 만드는 개인정보 보호 중심 웹앱입니다.

TContext는 교사를 점수화하거나 MBTI처럼 유형화하지 않습니다. AI가 만든 모든 문장과 분석 태그는 교사가 직접 검토·수정·삭제·확정합니다.

## 주요 기능

- 로그인 없는 약 20분 교사 인터뷰
- 유치원·초등·중학교·고등학교 및 8개 역할별 질문 분기, 중고등학교 담당 교과 선택
- 고정 핵심 질문과 최대 4개의 제한된 AI 후속 질문
- 직접 진술, AI 추론, 확인 필요 근거 구분
- 7개 모듈의 Zod 검증 구조화 프로필
- 교사가 모든 문장과 controlled tag를 검토하는 편집 화면
- 연수용으로 입력 단계는 차단 없이 규칙 기반 개인정보 경고만 표시하고(교사가 고치거나 그대로 계속), 최종 OpenAI 개인정보 검토와 경고 확인 후 로컬 내보내기를 제공
- 수업별 작업 YAML과 실행 지침을 포함한 범용 Markdown 다운로드·복사·인쇄
- 저장 없이 전체 기능 사용
- 별도 동의가 있을 때만 최종 결과를 Supabase에 선택 저장
- 제출 ID와 일회성 삭제 코드를 이용한 비로그인 삭제
- 일일 정리 간격을 포함한 최대 365일 실제 보유기간과 보호된 Vercel Cron 삭제

## 서비스 흐름

1. 개인정보 입력 주의사항 확인
2. 학교급과 역할 선택, 중고등학교는 담당 교과 선택
3. 한 화면에 한 질문씩 답변
4. 필요한 경우에만 AI 후속 질문
5. 구조화 프로필 초안 생성
6. 근거 상태별 문장과 AI 작성 제목·요약·원칙·지침 수정·삭제·확인
7. 분석 태그 확인
8. 개인정보 최종 검토(수정 또는 명시적 경고 확인)
9. Markdown 다운로드·복사·인쇄
10. 개인정보 검토가 `clear`인 경우에만 원하는 최종 결과 기여
11. 저장 영수증과 삭제 코드 보관

원본 답변은 React 메모리에만 남으며 Web Storage, 쿠키, IndexedDB에 기록하지 않습니다. `sessionStorage`에는 학교급·역할·중고등학교 담당 교과·현재 질문 위치 같은 비민감 진행 메타데이터만 남습니다. 새로고침하거나 탭을 닫으면 답변을 복구할 수 없습니다.

## 로컬 프로파일 보관과 버전 기록

교사가 로컬 저장을 켠 경우에만 확정본과 편집 초안을 이 브라우저의 IndexedDB에 최대 10개 보관합니다. `/profiles`에서 다시 열기·수정·삭제·JSON 백업 가져오기를 할 수 있고, 저장 동의 없이도 Markdown·JSON 다운로드와 JSON을 메모리에만 열기가 가능합니다. 서버에 보내는 선택적 기여와는 별개입니다. 공용 기기에서는 보관에 주의하고, 브라우저 데이터 정리로 사라질 수 있으므로 JSON 백업을 권장합니다.

내용을 바꾸어 확정하면 이전 확정본을 프로파일마다 최대 5개 보관합니다. 전체본 Markdown 내용이 같으면 새 버전을 만들지 않습니다. 버전 기록에서 바뀐 영역과 현재 문서를 비교하고 이전 버전을 복원하거나 삭제할 수 있습니다. 복원하면 그 버전의 원래 확정일을 유지하고, 지금 확정본은 이력에 남습니다. 편집 중인 초안이 있으면 먼저 확정하거나 버려야 복원할 수 있습니다.

연결된 확정본과 현재 문서 내용이 같을 때 Markdown 복사·다운로드와 skill ZIP 다운로드가 성공하면 대상별 최근 내보내기 기록을 최대 10건 보관합니다. 기록은 대상·형식·내보낸 날짜·확정일만 담으며 내보낸 내용, 모듈 선택, 외부 계정 정보는 저장하지 않습니다. 문서를 바꾸면 이전 버전을 내보낸 곳과 교체 방법을 안내하지만, 외부 서비스에 실제로 등록했는지는 알 수 없습니다.

기존 v1 기록은 읽을 때 v2로 변환하고 다음 쓰기에서 저장합니다. JSON 백업 형식은 유지하며 선택한 현재 확정본 또는 초안 하나만 담습니다. 버전 이력과 내보내기 기록은 백업에 포함하지 않습니다.

“이 탭의 모든 기록 삭제”는 메모리와 진행 메타데이터를 지우며 저장된 프로파일은 유지합니다. `/profiles` 또는 `/privacy`의 “로컬 저장 끄고 모두 삭제”는 IndexedDB와 저장 설정을 지웁니다. 로컬 문서는 교사나 브라우저가 삭제할 때까지 보관하며 서버 기여의 보유기간과는 다릅니다.

## 기술 구성

- Next.js 16 App Router, React 19, TypeScript strict
- Tailwind CSS 4, shadcn/ui, Lucide
- React Hook Form, Zod
- OpenAI JavaScript SDK와 Responses API Structured Outputs
- Supabase JavaScript SDK, PostgreSQL RLS
- Vitest, React Testing Library, Playwright
- pnpm, ESLint, Prettier
- Vercel

OpenAI와 Supabase Secret Key를 사용하는 코드는 모두 Next.js Route Handler 및 `server-only` 모듈에 한정됩니다. 브라우저에서 두 서비스로 직접 요청하지 않습니다.

## OpenAI 모델

| 작업                           | 환경 변수                | 기본값          | reasoning effort |
| ------------------------------ | ------------------------ | --------------- | ---------------- |
| 후속 질문 판단·생성            | `OPENAI_INTERVIEW_MODEL` | `gpt-5.6-luna`  | `none`           |
| 전체 프로필·Markdown 내용 생성 | `OPENAI_PROFILE_MODEL`   | `gpt-6-luna`    | `medium`         |
| 최종 개인정보 검토             | `OPENAI_PRIVACY_MODEL`   | `gpt-5.6-terra` | `low`            |

모델은 환경 변수로 교체할 수 있습니다. 교체 전 Structured Output 호환성, Zod 검증, 충실성, 개인정보 평가를 다시 실행해야 합니다. 비용은 OpenAI 계정의 해당 모델 입력·출력 토큰 단가에 따라 달라지므로 운영 시 실제 사용량과 공식 가격표를 확인하세요. 애플리케이션 로그에는 모델명, 처리 시간, 토큰 사용량, 성공 여부만 남기며 질문·답변·프로필 본문은 남기지 않습니다.

## Supabase 저장 구조

`public.teacher_context_submissions`에는 사용자가 최종 확인하고 명시적으로 동의한 경우에만 다음을 저장합니다.

- canonical `profile_json`
- 동일 JSON에서 만든 `profile_markdown`
- 사용자가 확인한 `confirmed_tags`
- 최종 `privacy_review`
- 학교급·역할·중고등학교 담당 교과 및 스키마·프롬프트·앱·동의·모델 버전
- 동의 시각, 보유 만료 시각
- 삭제 코드의 해시

원본 인터뷰의 전사본이나 별도 답변 필드, 이름, 이메일, IP 주소, 실제 학교명, 학생명, 브라우저 식별자, 삭제 코드 원문은 저장하지 않습니다. 교사가 근거별 문장과 AI 작성 제목·요약·원칙·지침을 검토한 최종 프로필만 선택적으로 저장하며, 이 프로필에는 학교급·학년·교과·대략적인 학급 규모·수업 환경·익명 집단 경향처럼 인터뷰에서 확인한 수업 맥락이 요약될 수 있습니다. RLS를 강제하고 `anon` 및 `authenticated`에는 읽기·쓰기 정책과 권한을 주지 않습니다.

## 선택적 데이터 기여

Markdown 다운로드가 가장 중요한 동작이며 데이터 기여는 별도 보조 동작입니다. 체크박스는 기본 해제 상태이고, 저장 항목·목적·최대 365일 실제 보유기간을 확인한 사용자가 명시적으로 동의해야만 서버가 저장합니다. 기본 정책에서는 일일 정리 작업이 끝날 때까지의 최대 하루를 보유기간 안에 포함하기 위해 기여 364일 뒤 삭제 대상으로 전환합니다.

저장 시 반환되는 `tcontext-submission-receipt-{submissionId}.txt`에는 제출 ID와 일회성 삭제 코드가 들어 있습니다. 로그인이나 이메일을 수집하지 않으므로 이 코드를 잃으면 제출물을 다시 찾거나 삭제하기 어렵습니다.

삭제는 `/delete`에서 제출 ID와 삭제 코드를 입력해 실행합니다. 서버는 코드 원문을 저장하지 않고 안전한 해시만 비교합니다. 저장된 프로필을 공개 API로 다시 조회하는 기능은 없습니다.

## 관리자 문서 열람

`/admin`은 운영자가 명시적 동의를 받아 저장된 최종 문서를 읽기 전용으로 확인하는 비공개 화면입니다. 목록·학교급 필터·상세 문서·저장된 Markdown 원문과 다운로드를 제공하며, 삭제 코드 해시와 원본 인터뷰 답변은 조회하지 않습니다. 공개 메뉴에는 관리자 링크를 노출하지 않습니다.

로컬 관리자 자격증명은 다음 명령으로 생성합니다. 비밀번호는 한 번만 표시되므로 비밀번호 관리자에 보관하고 개발 서버를 다시 시작하세요.

```bash
pnpm admin:setup
```

Vercel에서는 생성된 `ADMIN_PASSWORD_HASH`, `ADMIN_SESSION_SECRET`, `ADMIN_SESSION_TTL_HOURS`를 Preview와 Production에 각각 설정합니다. 관리자 세션은 서명된 HttpOnly 쿠키를 사용하며 기본 유효시간은 8시간입니다.

## Markdown

구조화 JSON이 canonical source이며 Markdown은 그 JSON에서 결정적으로 생성됩니다. 전체본의 문서 형식 2.0에는 익명 메타데이터, 목적과 해석 원칙, 근거 상태가 구분된 7개 모듈, 수업 설계 원칙, 지원 고려사항, 현실적 제약과 대체안, AI 협업 지침, 생성 결과 점검표가 포함됩니다. 분석용 태그는 canonical JSON에만 유지하고 수업 설계용 본문에는 노출하지 않습니다.

전체본 끝에는 교과·단원·성취기준·시간처럼 수업마다 달라지는 정보를 적는 YAML 양식과 다른 AI에 함께 전달할 짧은 실행 프롬프트가 들어갑니다. 현재 수업의 정보가 장기 교사 프로필과 다르면 현재 작업 정보를 우선합니다. 관리자 화면은 새 형식과 이미 동의받아 저장된 구형 Markdown을 모두 검증해 열람합니다.

결과 화면의 “필요한 만큼만 전달하기”에서 세 형식을 선택해 실제 전달 내용을 미리보고, 복사하거나 BOM을 포함한 UTF-8 Markdown으로 내려받을 수 있습니다. AI 활용 가이드의 교사 Markdown 다운로드에서도 같은 형식을 고를 수 있습니다.

| 형식        | 담는 내용                                                                                                                    |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 전체본      | 기존 문서 형식 2.0의 모든 모듈과 수업 작업 양식                                                                              |
| 핵심본      | 교사가 검토한 전체·모듈 요약과 수업 원칙·학급 지원·제약·AI 협업 지침. 개별 진술 문장과 수업별 작업 양식·실행 프롬프트는 생략 |
| 모듈 선택본 | 선택한 모듈과 선택 섹션. 포함 범위 안내와 AI 협업 지침·판단 경계는 항상 포함                                                 |

핵심본 2.0은 교사가 검토한 요약과 종합 목록을 원문 그대로 담습니다. 사용 규칙에서 AI가 종합하고 교사가 확인한 내용임을 밝히며, 개별 진술 근거가 필요하면 전체본이나 모듈 선택본을 사용합니다. 중복된 목록 항목도 원래 순서대로 유지합니다. 기준 시점은 문서 앞에 한 번 표시합니다.

핵심본과 모듈 선택본은 AI 호출 없이 원문을 골라 구성하며, 문장을 자르거나 다시 쓰지 않습니다. 기준 시점은 현재 내용과 일치하는 연결된 로컬 확정본의 확정일을 쓰며, 연결되지 않았거나 읽지 못하거나 내용이 다르면 생성일을 한국 시간 기준으로 표시합니다. 모듈 선택본은 최소 한 영역을 골라야 합니다. 변형본과 선택 상태는 브라우저 메모리에만 두며 저장하지 않습니다. 기존 전체본 출력, 모듈 선택본 1.0, JSON 백업, 기여 데이터와 skill ZIP의 전체본 참고 파일은 유지합니다.

기존 “짧은 AI 컨텍스트 복사” 버튼은 Markdown “핵심본 복사”로 바뀌었습니다. 데이터베이스 저장을 거부해도 수업 설계용 Markdown 다운로드·전체 컨텍스트 복사·일반 텍스트 복사·핵심본 복사·인쇄와 세 형식 내보내기를 모두 사용할 수 있습니다.

AI 활용 가이드의 `teacher-context.zip`은 `SKILL.md` 본문에 사용 원칙과 교사의 핵심 맥락을 담고, `references/teacher-profile.md`에는 기존 전체본을 그대로 둡니다. 핵심 맥락에는 Markdown 내보내기와 같은 기준 시점을 전달합니다. 공개 Agent Skills 형식 검사를 통과한 패키지만 내려받으며, 본문이 500줄 또는 8,000자를 넘으면 기존 지침 중심 패키지로 대체하고 대화 첨부 방식을 안내합니다. 지침 전용 `SKILL.md`는 그대로 제공합니다.

## 로컬 실행

요구 사항:

- Node.js 22 이상
- pnpm 11

```bash
pnpm install
Copy-Item .env.example .env.local
pnpm dev
```

`http://localhost:3000`을 엽니다. 비밀값이 없어도 랜딩, 개인정보 안내, 가상 예시와 일부 로컬 UI를 확인할 수 있지만 AI 생성과 선택 저장에는 서버 환경 변수가 필요합니다.

## 환경 변수

```dotenv
OPENAI_API_KEY=
OPENAI_INTERVIEW_MODEL=gpt-5.6-luna
OPENAI_PROFILE_MODEL=gpt-6-luna
OPENAI_PRIVACY_MODEL=gpt-5.6-terra

SUPABASE_URL=https://ftvrortfrobyfekmiwve.supabase.co
SUPABASE_SECRET_KEY=

DATA_RETENTION_DAYS=365
CONSENT_VERSION=1.0
PROFILE_SCHEMA_VERSION=1.0

DELETE_TOKEN_PEPPER=
PRIVACY_REVIEW_SIGNING_SECRET=
CRON_SECRET=

UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
RATE_LIMIT_SECRET=
RATE_LIMIT_TEACHERS_PER_NETWORK=100
RATE_LIMIT_AI_PER_MINUTE=300
RATE_LIMIT_AI_PER_DAY=7500

ADMIN_PASSWORD_HASH=
ADMIN_SESSION_SECRET=
ADMIN_SESSION_TTL_HOURS=8

NEXT_PUBLIC_APP_NAME=TContext
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

`OPENAI_API_KEY`, `SUPABASE_SECRET_KEY`, `DELETE_TOKEN_PEPPER`, `PRIVACY_REVIEW_SIGNING_SECRET`, `CRON_SECRET`, `UPSTASH_REDIS_REST_TOKEN`, `RATE_LIMIT_SECRET`, `ADMIN_PASSWORD_HASH`, `ADMIN_SESSION_SECRET`은 서버 전용입니다. `NEXT_PUBLIC_` 접두사를 붙이거나 저장소에 커밋하지 마세요. `.env.local`은 `.gitignore`에 포함되어 있습니다.

`PRIVACY_REVIEW_SIGNING_SECRET`은 선택적 기여에 필요한 32자 이상의 무작위 값입니다. 최종 OpenAI 개인정보 검사가 `clear`이면 서버가 정규화한 프로필 JSON의 SHA-256과 검사 결과, 발급 시각에 HMAC 서명한 토큰을 브라우저 메모리로 돌려주고, 기여 API는 OpenAI를 다시 호출하지 않고 이 서명과 1시간 만료만 검증합니다. 토큰은 서버에 저장하지 않습니다. 값이 없으면 문서 생성·다운로드는 그대로 동작하고 기여만 거부됩니다. 값을 바꾸면 이미 발급된 토큰은 모두 무효가 됩니다.

`UPSTASH_REDIS_REST_URL`·`UPSTASH_REDIS_REST_TOKEN`과 32자 이상의 `RATE_LIMIT_SECRET`을 모두 설정하면 요청 제한 횟수를 서버 인스턴스끼리 공유합니다. Vercel Marketplace에서 Upstash Redis를 연결하면 자동으로 들어오는 `KV_REST_API_URL`·`KV_REST_API_TOKEN` 이름도 인식합니다. 연수처럼 한 학교 네트워크(같은 공인 IP)에서 수십 명이 동시에 쓰는 상황을 기준으로, 10분 창마다 브라우저 탭별 한도와 네트워크 한도(교사 `RATE_LIMIT_TEACHERS_PER_NETWORK`명 기준, 기본 100명)를 따로 셉니다. OpenAI를 호출하는 요청은 서비스 전체 분당·일일 상한(기본 300회·7,500회, 하루 교사 약 300명)에도 셉니다. 저장소에는 IP와 탭 ID 원문을 보내지 않고, 한국 시간 자정마다 바뀌는 키로 HMAC한 값만 최대 10분 동안 둡니다. 값이 없거나 저장소가 응답하지 않으면 인스턴스별 메모리 제한으로 자동 전환해 서비스는 계속 동작합니다. 자세한 한도와 설정 절차는 [docs/deployment.md](docs/deployment.md#요청-제한과-동시-접속)를 참고하세요.

`DATA_RETENTION_DAYS`는 일일 정리 지연까지 포함해 행이 실제로 저장될 수 있는 최장 일수입니다. 삭제 대상 전환 시각은 `consented_at + max(DATA_RETENTION_DAYS - 1, 0)일`로 계산합니다. 값이 `1`이면 기여 즉시 삭제 대상이 되고 다음 일일 정리 주기 안에 삭제됩니다.

## Supabase 마이그레이션

공유 운영 프로젝트 `dawithstory`의 연결과 TContext 테이블을 Supabase CLI v3에서 확인합니다.

```bash
supabase link ftvrortfrobyfekmiwve
supabase db query --remote --read-only "select to_regclass('public.teacher_context_submissions') as submissions"
```

아래 파일은 이미 반영된 초기 구조를 설명합니다. 공유 DB에 다시 적용하지 마세요.

- `supabase/migrations/202607300001_create_teacher_context_submissions.sql`
- `supabase/migrations/202607300002_create_analytics_views.sql`
- `supabase/migrations/202607310001_allow_immediate_retention_eligibility.sql`

첫 마이그레이션은 테이블, 제약조건, 인덱스, RLS와 최소 권한을 만듭니다. 두 번째는 5건 미만 집단을 제외하는 서버 전용 집계 뷰를 만듭니다. 만료 삭제는 보호된 Next.js Route Handler가 서버 전용 Supabase 클라이언트로 직접 수행합니다.

## 검사와 테스트

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm test:e2e
```

CI에서는 OpenAI SDK와 Supabase 클라이언트를 모킹하며 실제 API나 운영 데이터베이스를 호출하지 않습니다.

## Vercel 배포

운영 주소: [https://tcontext.vercel.app](https://tcontext.vercel.app)

1. GitHub `hjpapa/tcontext` 저장소를 Vercel `tcontext` 프로젝트에 연결합니다.
2. Vercel Marketplace에서 Upstash Redis(무료 플랜)를 만들어 프로젝트에 연결합니다. 연수처럼 동시 접속이 많은 사용에 필요합니다.
3. `.env.example`의 값을 Preview와 Production에 각각 설정합니다.
4. 두 환경에는 서로 독립된 `DELETE_TOKEN_PEPPER`, `PRIVACY_REVIEW_SIGNING_SECRET`, `CRON_SECRET`, `RATE_LIMIT_SECRET`을 사용합니다.
5. Preview에서 전체 흐름과 모바일 화면을 확인하고 `/api/health`의 `sharedRateLimit`이 `configured`인지 봅니다.
6. 통과한 `main` 커밋을 Production으로 승격합니다.

`vercel.json`의 Cron은 매일 삭제 대상이 된 행을 정리합니다. 기본 365일 정책은 364일째 삭제 대상으로 전환해 다음 일일 실행까지 포함한 실제 보유기간이 최대 365일을 넘지 않게 합니다. 상세 운영 절차는 [docs/deployment.md](docs/deployment.md)를 참고하세요.

## 문서

- [제품 명세](docs/product-spec.md)
- [개인정보 보호 설계](docs/privacy-design.md)
- [데이터 사전](docs/data-dictionary.md)
- [프롬프트 설계](docs/prompt-design.md)
- [질문 은행](docs/question-bank.md)
- [평가와 테스트](docs/evals.md)
- [배포와 운영](docs/deployment.md)

## 알려진 한계

- 개인정보 탐지는 규칙과 AI를 함께 사용해도 모든 문맥상 식별 정보를 찾는다고 보장할 수 없습니다.
- 응답 품질과 비용은 모델 버전과 사용자의 답변 길이에 따라 달라집니다.
- 삭제 코드를 분실하면 로그인·이메일이 없어 제출물을 찾아줄 수 없습니다.
- 공유 요청 제한 저장소가 없거나 장애일 때는 인스턴스마다 따로 세므로 서비스 전체 AI 상한이 실행 중인 인스턴스 수만큼 느슨해집니다.
- 서비스 전체 일일 AI 상한에 도달하면 상한이 풀릴 때까지 모든 사용자의 AI 요청(후속 질문, 초안 생성, 다시 쓰기, 최종 개인정보 검사)이 거부됩니다. 큰 연수 전에는 `RATE_LIMIT_AI_PER_DAY`를 확인하세요.
- 분석 태그는 사용자가 확인한 제한 어휘이며 교사의 전문성 평가나 순위에 사용할 수 없습니다.

## 라이선스와 운영 책임

교육 현장에서 실제 운영하기 전 조직의 개인정보 처리방침, 위탁·국외 이전 여부, 보유기간, 민원·삭제 대응 절차에 대해 별도 법률·보안 검토가 필요합니다.
