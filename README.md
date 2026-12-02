<div align="center">

# Studia

**강의 자료를 올리면 AI가 예습, 페이지별 설명, 퀴즈, 복습 테스트까지 이어 주는 학습 보조 서비스**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_+_SQLite-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Auth.js](https://img.shields.io/badge/Auth.js_(Google)-000000?style=flat-square&logo=auth0&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

> 2026년 여름 시애틀 창업 연수(과기정통부 지원, 42경산 운영, WTIA 공동 주관)에서 고안하고 혼자 개발했습니다. 시애틀 테크 위크에서 현지 대학생 20명 이상을 인터뷰해 기능 우선순위를 다시 정했습니다.

## 문제

학생들은 예습과 복습이 효과가 있다는 걸 알면서도 번거로워서 건너뜁니다. 자료를 미리 훑고, 문제를 만들고, 끝나고 다시 점검하는 일을 AI가 대신 준비해 주면 학생은 공부 자체에만 시간을 쓸 수 있습니다.

## 학습 흐름

| 단계 | 하는 일 |
|:--|:--|
| 1. 업로드 | PDF나 PPTX(최대 40MB)를 올립니다. PPTX는 LibreOffice로 PDF로 바꿔 처리합니다. |
| 2. 개념 나누기 | AI가 문서 전체를 읽고, 슬라이드 경계가 아니라 주제가 바뀌는 곳에서 섹션을 나눕니다. |
| 3. 범위 선택 | 오늘 공부할 섹션 범위를 고릅니다. |
| 4. 예습 | 범위 전체의 핵심 개념을 한 화면 분량으로 요약해 보여 줍니다. |
| 5. 페이지 학습 | 페이지마다 원본 화면 옆에 AI 설명과 페이지 노트가 붙고, 섹션이 끝나면 퀴즈(객관식, OX, 단답형)가 나옵니다. 막히면 현재 섹션을 기준으로 답하는 채팅에 물어볼 수 있습니다. |
| 6. 복습 | 고른 범위 전체로 복습 테스트를 만들고, 원하면 문제를 더 생성합니다. |

## 신경 쓴 부분

- **손글씨·스캔 페이지 처리.** 텍스트 레이어가 없는 PDF는 화살표나 깨진 글자만 100자 넘게 뽑히기도 합니다. 글자·숫자 비율로 이런 페이지를 걸러 내고, 해당 페이지는 이미지로 바꿔 멀티모달 모델에 보냅니다.
- **필요 없는 호출 줄이기.** 목차, 참고문헌, 감사 페이지처럼 설명이나 퀴즈가 필요 없는 섹션은 네트워크 호출 없이 로컬 휴리스틱으로 먼저 걸러 냅니다.
- **한국어/영어 전환.** 언어 지시를 모든 프롬프트 끝에 한 곳에서 붙여, 템플릿이 늘어도 언어 설정은 한 군데만 관리합니다.
- **같은 파일 재업로드 방지.** 문서 내용 해시를 저장해 같은 자료를 다시 처리하지 않습니다.
- **운영 기능.** Google 로그인, 폴더 단위 자료 정리, 학습 완료 상태, 사용자 피드백·문의 페이지, 관리자 통계(업로드 사용자 비율 등)를 넣었습니다.

## 프로젝트 구조

```
app/
  api/upload       PDF·PPTX 업로드, 텍스트 추출
  api/learn        pre-learning · explanation · page-note · quiz · review 생성
  api/chat         섹션 기반 질문 답변
  study/[id]       학습 화면 (범위 선택 ▸ 예습 ▸ 페이지 학습 ▸ 복습)
lib/
  ai.ts            Gemini 호출, 언어 처리
  prompts.ts       단계별 프롬프트 템플릿
  contentGate.ts   섹션별 생성 여부 판단, 깨진 텍스트 감지
  sectioning.ts    개념 단위 섹션 나누기
  pptxConvert.ts   PPTX를 PDF로 변환
prisma/            SQLite 스키마와 마이그레이션
deploy/            VM 배포 스크립트, Caddy 설정
```

## 실행 가이드

처음 받는 사람이 그대로 따라 할 수 있게 단계마다 실제 실행 화면을 붙였습니다. 화면은 모두 `GEMINI_API_KEY` 없이 실제로 실행해서 찍었습니다. 로그인 이후 화면은 Google 계정 대신 테스트 계정(Demo Student)으로 찍었습니다.

### 준비물

| 도구 | 확인 명령 | 설치 |
|:--|:--|:--|
| Git | `git --version` | macOS: `xcode-select --install`, Ubuntu: `sudo apt install git` |
| Node.js 22, npm | `node -v`, `npm -v` | [nodejs.org](https://nodejs.org)에서 LTS 설치 (캡처 환경: Node v22.23.5, npm 10.9.9) |
| LibreOffice (선택) | `soffice --version` | PPTX를 올릴 때만 필요합니다. PDF만 쓴다면 없어도 됩니다. |

필요한 키는 두 가지입니다. 둘 다 없어도 서버는 뜨지만, 할 수 있는 일이 달라집니다.

| 값 | 어디서 받나 | 없으면 |
|:--|:--|:--|
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/apikey)에서 **Create API key** | 업로드와 학습 화면은 동작합니다. 대신 AI 요약, 설명, 퀴즈, 채팅 답변이 앱에 들어 있는 기본 문구로 채워집니다. |
| `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | [Google Cloud Console](https://console.cloud.google.com/apis/credentials)에서 **OAuth 2.0 클라이언트 ID(웹 애플리케이션)** 생성. 승인된 리디렉션 URI에 `http://localhost:3000/api/auth/callback/google` 추가 | **Google로 로그인** 버튼을 눌러도 로그인되지 않습니다. |

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/study-assistant.git
cd study-assistant
```

<img src="docs/images/01-clone.png" width="640" alt="git clone 실행 결과">

### 2단계. Node 버전 확인

```bash
node -v && npm -v
```

<img src="docs/images/02-node.png" width="640" alt="node, npm 버전">

### 3단계. 패키지 설치

```bash
npm ci
```

`added ... packages`가 나오면 끝난 것입니다. `npm warn deprecated`와 `vulnerabilities` 안내는 설치 실패가 아니라서 그대로 넘어가도 됩니다.

<img src="docs/images/03-npm-ci.png" width="720" alt="npm ci 실행 결과">

### 4단계. `.env` 만들기

```bash
cp .env.example .env
```

`.env.example`은 배포용 값으로 채워져 있어서, 내 컴퓨터에서 돌릴 때는 `.env`를 아래처럼 고칩니다. `AUTH_SECRET`은 `openssl rand -base64 32` 결과를 붙여 넣습니다.

```env
AUTH_URL=http://localhost:3000
AUTH_SECRET=여기에_openssl_rand_결과
AUTH_TRUST_HOST=true
AUTH_GOOGLE_ID=발급받은_클라이언트_ID
AUTH_GOOGLE_SECRET=발급받은_클라이언트_보안_비밀
GEMINI_API_KEY=발급받은_Gemini_키
DATABASE_URL=file:./dev.db
UPLOADS_DIR=./uploads
ADMIN_EMAIL=관리자_페이지를_볼_Google_계정_이메일
```

아래 화면은 키 칸을 비워 둔 채 비밀값 줄만 빼고 확인한 모습입니다.

<img src="docs/images/04-env.png" width="640" alt=".env 확인">

### 5단계. Prisma Client 만들기

```bash
npx prisma generate
```

<img src="docs/images/05-prisma-generate.png" width="720" alt="prisma generate 결과">

### 6단계. 데이터베이스 만들기

```bash
npx prisma migrate deploy
```

`dev.db`가 만들어지고 마이그레이션 5개가 적용되면 `All migrations have been successfully applied.`가 나옵니다. 중간의 `Update available` 상자는 버전 안내라서 무시해도 됩니다.

<img src="docs/images/06-prisma-migrate.png" width="720" alt="prisma migrate deploy 결과">

### 7단계. 개발 서버 실행

```bash
npm run dev
```

`✓ Ready`가 보이면 브라우저에서 http://localhost:3000 을 엽니다. 이 터미널은 켜 둔 채로 둡니다.

<img src="docs/images/07-dev.png" width="720" alt="npm run dev 실행 결과">

### 8단계. 로그인

처음 열면 로그인 화면으로 이동합니다. 위쪽 `EN / 한국어`로 언어를 바꿀 수 있고, **Sign in with Google**을 눌러 로그인합니다.

| 영어 | 한국어 |
|:--:|:--:|
| <img src="docs/images/08-login.png" width="420" alt="로그인 화면"> | <img src="docs/images/08b-login-ko.png" width="420" alt="로그인 화면 한국어"> |

### 9단계. 라이브러리와 폴더

로그인하면 빈 라이브러리가 나옵니다. **New Folder**로 과목별 폴더를 만들 수 있습니다.

| 빈 라이브러리 | 폴더 이름 입력 |
|:--:|:--:|
| <img src="docs/images/09-library-empty.png" width="420" alt="빈 라이브러리"> | <img src="docs/images/10-new-folder.png" width="420" alt="새 폴더 입력"> |
| **폴더가 생긴 모습** | **폴더 안으로 들어간 모습** |
| <img src="docs/images/11-folder-created.png" width="420" alt="폴더 생성"> | <img src="docs/images/12-in-folder.png" width="420" alt="폴더 안"> |

### 10단계. 강의 자료 올리기

**Upload materials**를 눌러 PDF나 PPTX(최대 40MB)를 고릅니다. 캡처에서는 정렬 알고리즘 강의 6쪽짜리 예시 PDF를 올렸습니다. 업로드가 끝나면 바로 공부할 범위를 고르는 화면으로 넘어갑니다.

| 업로드 중 | 범위 선택 (Step 2) |
|:--:|:--:|
| <img src="docs/images/13a-uploading.png" width="420" alt="업로드 중"> | <img src="docs/images/13-range-select.png" width="420" alt="범위 선택"> |

왼쪽에는 페이지 미리보기가, 오른쪽에는 섹션 목록이 나옵니다. 키가 있으면 AI가 주제가 바뀌는 곳에서 섹션을 나누고, 키가 없으면 위 화면처럼 페이지 제목을 기준으로 단순하게 나눕니다(Introduction 5쪽, Summary 1쪽). 공부할 섹션을 체크하고 **Start studying**을 누릅니다.

### 11단계. 예습 (Step 3)

| 요약 준비 중 | 예습 화면 |
|:--:|:--:|
| <img src="docs/images/14a-prelearning-loading.png" width="420" alt="예습 로딩"> | <img src="docs/images/14-prelearning.png" width="420" alt="예습 화면"> |

키가 있으면 범위 전체의 핵심 개념을 한 화면 분량으로 요약합니다. 키가 없으면 위처럼 섹션 앞부분 글을 그대로 보여 줍니다. **Begin studying**을 누르면 페이지 학습으로 넘어갑니다.

### 12단계. 페이지 학습

왼쪽 목록이나 `‹ ›` 버튼으로 페이지를 넘깁니다. 위쪽 진행 막대에 몇 쪽째인지 나옵니다.

| 1쪽 | 2쪽 |
|:--:|:--:|
| <img src="docs/images/15-viewer.png" width="420" alt="페이지 학습 1쪽"> | <img src="docs/images/16-viewer-page2.png" width="420" alt="페이지 학습 2쪽"> |

### 13단계. AI에게 질문하기

오른쪽 아래 **Ask AI**를 누르면 지금 섹션을 기준으로 답하는 채팅 창이 열립니다.

| 채팅 창 | 질문을 보낸 뒤 |
|:--:|:--:|
| <img src="docs/images/17-chat-open.png" width="420" alt="채팅 창"> | <img src="docs/images/18-chat-answer.png" width="420" alt="채팅 답변"> |

오른쪽 답변은 키가 없을 때 나오는 기본 문구입니다. 키를 넣으면 같은 자리에 Gemini가 만든 답이 나옵니다.

### 14단계. 페이지 피드백

위쪽 **Page feedback**을 누르면 지금 페이지에 대한 의견을 남길 수 있습니다. 보낸 의견은 관리자 피드백 목록에 쌓이고 운영자 메일로도 전달됩니다. 캡처에서는 실제로 보내지 않고 입력 화면까지만 찍었습니다.

<img src="docs/images/19-feedback-modal.png" width="720" alt="페이지 피드백 입력">

### 15단계. 복습 테스트

**Final Review** 탭을 누르면 고른 범위 전체로 10문제(쉬움, 보통, 어려움 섞어서)가 나옵니다. 답을 적고 **Submit answers**를 누르면 점수가 나오고, **+ Add more questions**로 문제를 더 만들 수 있습니다.

<img src="docs/images/20-review.png" width="560" alt="복습 테스트">

### 16단계. 라이브러리에서 진행 상황 보기

라이브러리로 돌아오면 문서 카드에 학습 상태(학습 전, 학습 중, 완료)와 마지막으로 본 쪽이 표시됩니다. 연필 아이콘으로 이름을 바꾸고, 휴지통 아이콘으로 지울 수 있습니다.

| 영어 | 한국어 |
|:--:|:--:|
| <img src="docs/images/21-library-with-doc.png" width="420" alt="학습 중 문서"> | <img src="docs/images/22-library-ko.png" width="420" alt="학습 중 문서 한국어"> |

### 17단계. 문의, 관리자, 로그아웃

- **Contact**: 연락처와 문의 양식이 있습니다. 보낸 문의는 운영자 메일로 갑니다.
- **/admin**: `.env`의 `ADMIN_EMAIL`과 같은 계정으로 로그인했을 때만 열립니다. 전체 사용자 수, 자료를 올린 사용자 비율, 문서 수, 피드백 수를 보여 줍니다.
- **/feedback**: 관리자만 볼 수 있는 페이지 피드백 전체 목록입니다.
- **Sign out**을 누르면 로그인 화면으로 돌아갑니다.

| 문의 | 관리자 |
|:--:|:--:|
| <img src="docs/images/23-contact.png" width="420" alt="문의 페이지"> | <img src="docs/images/24-admin.png" width="420" alt="관리자 페이지"> |
| **피드백 목록** | **로그아웃 후** |
| <img src="docs/images/25-feedback-list.png" width="420" alt="피드백 목록"> | <img src="docs/images/26-signed-out.png" width="420" alt="로그아웃 후 로그인 화면"> |

### 서버 터미널에서 보이는 것

화면을 쓰는 동안 `npm run dev` 터미널에는 요청 로그가 쌓입니다. 업로드는 `POST /api/upload`, 예습·설명·퀴즈는 `POST /api/learn`, 채팅은 `POST /api/chat`입니다. 문제가 생기면 이 로그를 먼저 확인합니다.

<img src="docs/images/27-dev-log.png" width="720" alt="개발 서버 요청 로그">

### 자주 나는 문제

| 증상 | 해결 |
|:--|:--|
| **Sign in with Google**을 눌러도 로그인되지 않음 | `.env`의 `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`을 채웠는지, Google Cloud Console의 리디렉션 URI가 `http://localhost:3000/api/auth/callback/google`과 정확히 같은지 확인합니다. |
| 예습 요약, 설명, 채팅 답이 매번 비슷한 기본 문구로 나옴 | `GEMINI_API_KEY`가 비어 있는 상태입니다. 키를 넣고 `npm run dev`를 다시 실행합니다. |
| `/admin`을 열면 홈으로 돌아감 | 로그인한 계정 이메일이 `.env`의 `ADMIN_EMAIL`과 다릅니다. |
| PPTX 업로드가 실패함 | LibreOffice가 없거나 `soffice` 명령을 찾지 못한 경우입니다. LibreOffice를 설치하거나 `.env`에 `SOFFICE_PATH`로 실행 파일 경로를 지정합니다. |

## 배포

배포는 두 가지로 준비했습니다.

- [DEPLOY.md](./DEPLOY.md) Oracle Always Free VM + Docker Compose + Caddy(HTTPS), SQLite와 업로드 파일은 영구 볼륨에 저장
- [RAILWAY.md](./RAILWAY.md) Railway 배포, `/data` 볼륨 사용
