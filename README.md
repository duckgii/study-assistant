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

## 실행

```bash
cp .env.example .env    # GEMINI_API_KEY, AUTH_SECRET, Google OAuth 값 입력
npm install
npm run dev             # http://localhost:3000
```

배포는 두 가지로 준비했습니다.

- [DEPLOY.md](./DEPLOY.md) Oracle Always Free VM + Docker Compose + Caddy(HTTPS), SQLite와 업로드 파일은 영구 볼륨에 저장
- [RAILWAY.md](./RAILWAY.md) Railway 배포, `/data` 볼륨 사용
