![rect](https://capsule-render.vercel.app/api?type=rect&color=gradient&text=%20%20YEEUN%20%20&fontAlign=30&fontSize=30&textBg=true&desc=Welcome%20to%20my%20Github&descAlign=60&descAlignY=50)

## 👋 About Me

안녕하세요, **강예은 (Yeeun Kang)**입니다.

웹 서비스의 기획·개발·배포·운영을 경험했으며, **백엔드 개발과 데이터베이스, AI API 연동**을 중심으로 프로젝트를 진행하고 있습니다.

- 🎓 경성대학교 소프트웨어학과 · 2027년 2월 졸업 예정
- 💻 관심 분야: Backend, Full-stack, Database, AI Integration

[![Email](https://img.shields.io/badge/Email-Contact-20966A?style=flat-square&logo=naver&logoColor=white)](mailto:sugh002@naver.com)

---

## 🛠 Tech Stack

프로젝트에서 직접 사용한 기술을 중심으로 정리했습니다.

| 영역 | 기술 |
| :--- | :--- |
| **Backend** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) <br> ![JPA](https://img.shields.io/badge/JPA-3A3A3A?style=flat-square) ![REST API](https://img.shields.io/badge/REST%20API-3A3A3A?style=flat-square) |
| **Database & Infra** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black) <br> ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) ![Vercel](https://img.shields.io/badge/Vercel-171717?style=flat-square&logo=vercel&logoColor=white) |
| **Frontend** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-171717?style=flat-square&logo=nextdotjs&logoColor=white) <br> ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-725748?style=flat-square) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **AI Integration** | ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square) ![E5](https://img.shields.io/badge/E5%20Embeddings-20966A?style=flat-square) ![Qwen](https://img.shields.io/badge/Qwen%20LLM-615CED?style=flat-square) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |

---

## 🚀 Selected Projects

### 에이블리 링크 보드 · ABLY Link Board

![Live Service](https://img.shields.io/badge/서비스-개발·운영-20966A?style=flat-square) ![Individual Project](https://img.shields.io/badge/개인-프로젝트-64748B?style=flat-square)

에이블리 이벤트의 추천 링크 교환을 자동화한 모바일 웹 서비스입니다. 여러 단체 채팅방에서 교환 상대를 찾는 불편함을 개선하기 위해 직접 기획하고 개발했습니다.

**누적 이용자 약 5만 명**

- 링크 등록 및 자동 배정, 인증, 악성 링크 필터링 기능 구현
- Firebase에서 Supabase(PostgreSQL)로 전환하여 데이터베이스 구조 재설계
- PostgreSQL RPC 및 행 잠금을 활용한 동시 요청의 중복 배정 방지
- 데이터베이스 요청량 급증 원인 분석, 캐싱 및 운영 로직 개선

`React` `Vite` `Supabase` `PostgreSQL` `Vercel`

### FDS Monitor · 이상금융거래탐지 시스템

![Backend](https://img.shields.io/badge/Role-Backend-20966A?style=flat-square) ![Team](https://img.shields.io/badge/팀-프로젝트-64748B?style=flat-square)

실시간 금융 거래를 생성하고 AI 기반 위험도 분석 결과를 관제 대시보드로 제공하는 시뮬레이터입니다.

- Spring Boot 기반 거래 생성 및 데이터 스트리밍 구현
- MySQL 연동 및 FastAPI/XGBoost 분석 서버와 통신
- Qwen LLM 기반 AI 분석 보고서 생성 서버 연동

`Java` `Spring Boot` `MySQL` `FastAPI` `Qwen`

### ResuMatch · AI 이력서 분석 서비스

![Backend](https://img.shields.io/badge/Role-Backend-20966A?style=flat-square) ![Team](https://img.shields.io/badge/팀-프로젝트-64748B?style=flat-square)

PDF 이력서를 기반으로 지원 직무와의 적합도를 분석하고, 매칭 점수·키워드·AI 총평을 제공하는 서비스입니다.

- PDF 업로드·저장, 지원자 조회 및 분석 결과 제공 REST API 구현
- E5 임베딩 및 OpenAI API 연동
- AI 응답 파싱, JSON 예외 처리 및 데이터베이스 연동

`Java` `Spring Boot` `JPA` `MySQL` `Python` `OpenAI API`

### LifeFit · 공공임대주택 추천

![Hackathon](https://img.shields.io/badge/DIVE-2026-20966A?style=flat-square) ![Team](https://img.shields.io/badge/팀-프로젝트-64748B?style=flat-square)

생활권과 사용자 취향을 반영하여 공공임대주택을 추천하는 해커톤 프로젝트입니다.

- 공공데이터와 공간정보 기반 맞춤형 주택 추천 서비스 기획 및 개발 참여
- 지도와 주변 생활 인프라 정보를 활용한 주택 비교 및 상세 리포트 제공

`FastAPI` `PostGIS` `Vue.js` `Kakao Maps API`

### SnapSplit · 영수증 기반 정산 앱

![Frontend](https://img.shields.io/badge/Role-Frontend-20966A?style=flat-square)

영수증 OCR을 활용한 정산 서비스의 프론트엔드 개발에 참여했습니다.

- OCR 연동 및 정산 요청 흐름 구현
- Zustand 기반 전역 상태 관리 및 API 요청 레이어 분리

`React` `Zustand` `Naver CLOVA OCR`

---

## 🏅 Awards & Activities

| 기간 | 활동 |
| :--- | :--- |
| **2026.08** | **부산지역인재 장학생 (IT 분야)** · 한국예탁결제원 기부 |
| 2026.07 | 제3회 글로벌 데이터 해커톤 DIVE 2026 참가 및 수료 |
| **2025.08** | **부산지역인재 장학생 (IT 분야)** · 주택도시보증공사 기부 |

부산지역인재 IT 분야 장학생 **2년 연속 선발** (2025–2026)

---

## 🌱 Experience

| 기관 | 경험 |
| :--- | :--- |
| 토스씨엑스 | 데이터 라벨링 |
| 한국도로교통공단 | 국가근로장학생 · 운전면허 관련 행정 및 교육 지원, VR·PC 장비 관리 |
| 우체국 | 국가근로장학생 · 우편 접수·발송 및 행정업무 지원 |

