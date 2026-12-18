# 📌 FrigoGo 프로젝트 상세 기술 명세서

> **냉장고 속 남은 식재료 기반 AI 맞춤 레시피 추천 & 게이미피케이션 집밥 커뮤니티 플랫폼**
> * **배포 URL**: [https://frigogo.duckdns.org/](https://frigogo.duckdns.org/) (AWS EC2 · Ubuntu)
> * **배포 전용 레포지토리**: `/deploy-frigogo`

---

## 1. 프로젝트 개요 및 시스템 아키텍처

### ① 기획 배경 및 핵심 가치
- **문제 정의**: 1인 가구 및 자취생들이 냉장고 속 식재료를 제때 소비하지 못해 폐기하는 문제와, 매 끼니 보유 재료로 만들 수 있는 메뉴를 고민해야 하는 피로도를 해결하고자 기획했습니다.
- **서비스 핵심 전략**: OpenAI 기반 맞춤형 레시피 추천 기능에 **회원 성장형 게이미피케이션(경험치·레벨·뱃지 시스템)**과 **요리 인증 커뮤니티**를 결합하여, 지속적인 자발적 방문(Retention)을 유도하는 플랫폼을 구축했습니다.

### ② 전체 기술 스택 (Tech Stack)
- **Frontend**: React, TypeScript, CSS3, Zustand, React Query, Styled-components
- **Backend**: Node.js, NestJS, Prisma ORM, Swagger, JWT, OAuth 2.0
- **Database & Storage**: MySQL, Redis, AWS S3
- **Deployment**: AWS EC2, Ubuntu, Nginx, PM2

### ③ 인프라 및 배포 아키텍처 (AWS EC2 + Nginx + PM2)
단일 EC2 인스턴스(`t3.small`, Ubuntu) 환경에서 리소스 효율성과 보안성을 극대화하기 위해 **Nginx Reverse Proxy 기반 통합 운영 구조**를 설계하고 구축했습니다.

```text
[ Browser (사용자 접속) ]
         │
         ▼  (HTTP :80)
┌───────────────────────────────────────────────────────────┐
│                    AWS EC2 · Ubuntu                       │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │        Nginx (80번 포트 · 웹 서버 / Reverse Proxy)   │  │
│  └──────────────┬─────────────────────────┬────────────┘  │
│                 │ (정적 파일 서빙)         │ (API 프록시)   │
│                 ▼                         ▼               │
│  ┌──────────────────────────┐ ┌────────────────────────┐  │
│  │      React (Build)       │ │   NestJS (PM2 :10000)  │  │
│  │   /var/www/frigogo       │ │      frigogo-api       │  │
│  └──────────────────────────┘ └───────────┬────────────┘  │
│                                           │ (Localhost)   │
│                                           ▼               │
│  ┌─────────────────────────────────────────────────────┐  │
│  │        MySQL (:3306) + Redis (:6379) [외부 차단]     │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

- **정적 파일 서빙 최적화**: 프론트엔드 정적 파일(`/var/www/frigogo`)은 Nginx가 직접 서빙하고, API 요청은 내부 `127.0.0.1:10000`번 포트의 NestJS 백엔드로 프록시하도록 설정했습니다.
- **무중단 운영 및 보안**: NestJS 서버는 PM2로 데몬화하고, MySQL과 Redis 포트는 외부 인바운드를 전면 차단하여 `localhost` 내부 통신으로만 제한했습니다.

---

## 2. 핵심 기능 구현 상세 (담당 파트 중심)

### ① 통합 회원 인증 및 다중 소셜 로그인 (Local + OAuth 2.0)
- **로컬·소셜 통합 로그인**: 일반 로컬 이메일 회원가입/로그인과 함께 카카오, 구글, 네이버 OAuth 2.0 소셜 로그인을 통합 구현했습니다.
- **Provider 기반 계정 분리 모델링**: 동일한 이메일 주소를 사용하더라도 가입 경로(로컬 vs 소셜 공급자)에 따라 계정이 충돌하지 않도록 `Member` 테이블과 소셜 인증 전용 `AuthAccount` 테이블을 분리 설계했습니다.
- **JWT & Redis 기반 인가 및 보안**: NestJS Passport 기반 `JwtAuthGuard`를 통해 권한을 인가하고, Redis를 연동해 인증 세션을 고속 관리했습니다.

### ② 활동 기반 경험치(XP) 산출 및 자동 레벨업(Level-Up) 시스템
- **구간별 목표 XP 기반 레벨 판정**: Lv.1(`30 XP`)부터 Lv.30(`6000 XP`)까지 정의된 레벨별 목표 경험치 테이블(`LEVEL_SETTINGS`)을 기준으로 보유 XP를 비교해 현재 레벨(최대 30레벨)을 산출합니다.
- **전역 상태 기반 UI 동기화**: 변경된 경험치와 레벨 정보를 **Zustand** 전역 스토어에 반영해, 새로고침 없이 즉시 갱신되도록 구현했습니다.

### ③ 중앙 집중형 뱃지 해금 엔진 & 실시간 달성 모달 (Full-Stack)
- **뱃지 조건 판별 로직 중앙화 (`BadgeService`)**: 6개 이상의 핵심 유저 활동 도메인(및 `seed.ts` 기준 20종 뱃지, `30~100 XP` 보상)에서 중복 코드 없이 조건을 판별할 수 있도록 `checkAndAwardBadge(memberId, conditionType)` 메서드로 중앙화했습니다.
- **트랜잭션 기반 데이터 정합성 (`prisma.$transaction`)**: 뱃지 해금 기록 생성과 보상 XP 지급을 단일 DB 트랜잭션으로 처리하여 부분 실패를 원천 차단했습니다.

---

## 3. RESTful API 명세 (Swagger)
- **Swagger 주소**: [https://frigogo.duckdns.org/api-docs](https://frigogo.duckdns.org/api-docs)

---

## 4. ERD (Entity-Relationship Diagram)

> ※ 본 ERD는 프로젝트 초기 설계 단계 기준이며, 실제 구현(Prisma 스키마)에서는 `Member`·`AuthAccount`·`Badge`·`UserBadge` 모델 구조와 일부 확장 컬럼 및 복합 유니크 제약 조건으로 반영되었습니다. (이미지를 클릭하면 원본 크기로 확대해서 확인할 수 있습니다.)

### ① 회원 · 인증 · 뱃지 ERD (담당 영역)
[![회원 인증 ERD](https://github.com/user-attachments/assets/e64736a6-6e23-41bb-9ace-e18f37d68313)](https://github.com/user-attachments/assets/e64736a6-6e23-41bb-9ace-e18f37d68313)
[![회원 인증 ERD](https://github.com/user-attachments/assets/2f70f1cd-3a1a-4fe6-ac64-35f44f30649b)](https://github.com/user-attachments/assets/2f70f1cd-3a1a-4fe6-ac64-35f44f30649b)
[![뱃지 매핑 ERD](https://github.com/user-attachments/assets/ca181068-1bc9-44df-9f21-10ea13d87a1c)](https://github.com/user-attachments/assets/ca181068-1bc9-44df-9f21-10ea13d87a1c)

### ② 전체 ERD (참고용)
[![FrigoGo 전체 ERD](https://github.com/user-attachments/assets/f95cdda4-0973-4894-9232-fb54155a51df)](https://github.com/user-attachments/assets/f95cdda4-0973-4894-9232-fb54155a51df)

### ③ 핵심 설계 의도 및 변경 사항 요약
- **소셜·로컬 계정 충돌 방지**: `tbl_member.member_email`의 단독 유니크 제약을 제거하고, `tbl_auth_account`에 `(member_provider, member_provider_id)` 복합 유니크를 적용해 가입 경로별 독립 계정을 보장했습니다.
- **조건 기반 뱃지 및 중복 지급 방지**: `tbl_badge`에 해금 조건(`badge_condition_type`, `badge_condition_value`)과 보상 경험치(`badge_reward_xp`)를 분리해 뱃지 추가 시 코드 수정을 최소화했으며, `tbl_user_badge`에 `(member_id, badge_id)` 복합 유니크를 걸어 중복 해금을 차단했습니다.
- **초기 설계 대비 반영 사항**:
  - **명칭 대응**: 초기 ERD의 `tbl_user`·`tbl_user_auth`는 실제 Prisma 기준 `tbl_member`(`Member`)·`tbl_auth_account`(`AuthAccount`)와 대응됩니다.
  - **컬럼 확장**: 뱃지 UI 표현을 위해 실제 스키마에 `badge_category`, `unlocked_description`, `locked_description` 컬럼을 추가했습니다.

---

## 5. 트러블슈팅 (Troubleshooting)

### 🔧 Issue 1. 다중 로그인 Provider(소셜/로컬) 간 동일 이메일 가입 충돌 해결
- **문제 상황**: 초기 `Member` 모델의 `memberEmail` 필드에 단독 `@unique` 제약조건이 있어, 동일 이메일로 소셜 및 로컬 가입 시도 시 에러 발생.
- **해결 방법**: 단독 유니크 속성을 제거하고 소셜 계정 테이블(`AuthAccount`)에 `(provider, providerId)` 복합 유니크(`@@unique`)를 설정하여 플랫폼별 독립 가입을 보장했습니다.

### 🔧 Issue 2. 배포 환경 전환 시 콜백/API 경로 불일치 및 소셜 프로필 이미지 대체 노출 해결
- **문제 상황**: 배포 환경 전환 시 콜백/API 경로 불일치 문제와 함께, 소셜 로그인 사용자에게 소셜 프로필 이미지 대신 기존 로컬 로그인 기본 이미지가 노출되는 현상 발생.
- **해결 방법**: 배포 환경의 콜백/API 경로를 서버 주소(`16.184.30.214`) 및 Nginx 프록시 구조에 맞게 정렬하고, 소셜 계정 프로필 이미지가 정상 반영되도록 연동 및 Fallback 로직을 정비해 해결했습니다.

### 🔧 Issue 3. 뱃지 해금 조건 판별 타입 불일치 및 프로필 UI 상태 비동기화 해결
- **문제 상황**: 백엔드 응답 타입과 프론트엔드 조건식 불일치로 뱃지가 잠금 상태로 표시되거나 프로필 수치가 고정되는 현상.
- **해결 방법**: 백엔드 응답 데이터와 프론트엔드 해금 판별 기준을 일관되게 맞추고, Zustand 전역 스토어를 통해 레벨·경험치·해금 뱃지 상태가 갱신될 때 새로고침 없이 즉시 업데이트되도록 연동했습니다.