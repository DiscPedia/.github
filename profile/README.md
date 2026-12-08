<img src="./assets/banner.png" alt="DiscPedia — 내 음반 컬렉션을 기록하세요" width="100%" />

# **DiscPedia**

> 건국대 컴퓨터공학부 2026년 2학기 졸업프로젝트2 과목의 결과물임

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)](https://expo.dev/)
[![Java](https://img.shields.io/badge/Java-17-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-brightgreen?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![AWS](https://img.shields.io/badge/AWS-EC2-yellow)](https://aws.amazon.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-success)](https://github.com/features/actions)

## 📋 프로젝트 개요

**DiscPedia**는 LP·CD를 모으는 사람을 위한 **음반 컬렉션 기록 서비스**입니다.
가지고 있는 음반을 정리하고, 지금 얼마의 가치인지, 좋아하는 아티스트가 새 음반을 냈는지 한곳에서 확인할 수 있습니다.

### 🎯 핵심 특징
- **컬렉션과 위시리스트**: 보유 음반과 갖고 싶은 음반을 나눠 기록하고 구매가·상태·구입처·메모를 함께 남깁니다.
- **포트폴리오 리포트**: 컬렉션의 총 가치와 전월 대비 변화, 월별 추이, 장르별 분포를 보여 줍니다. 시세는 매일 갱신됩니다.
- **신보·시세 알림**: 관심 아티스트의 신보·예약판매, 위시리스트 목표가 도달, 시세 변동을 앱 푸시로 알려 줍니다.
- **AI 음반 추천**: 내 컬렉션과 리뷰를 바탕으로 음반을 추천받고, 대화로 원하는 음반을 찾습니다.
- **리뷰와 신고**: 별점과 리뷰를 남기고 좋아요를 누릅니다. 부적절한 리뷰는 신고하면 숨겨집니다.
- **웹과 앱 동시 제공**: 같은 REST API 위에서 웹(React)과 Android 앱(React Native)을 함께 제공합니다.

### 📊 프로젝트 정보
- **개발 기간**: 2026.04 ~ 2026.12
- **참여 인원**: 4명
- **웹**: https://discpedia-frontend.vercel.app
- **Android 앱**: Google Play 비공개 테스트 중
- **배포 환경**: AWS EC2 + Docker Compose + GitHub Actions (서버), Vercel (웹), EAS Build · EAS Update (앱)

## 📱 화면

| 홈 · AI 추천 | 음반 상세 · 리뷰 | 컬렉션 |
| :---: | :---: | :---: |
| <img src="./assets/screen-home.png" width="240" alt="홈 화면" /> | <img src="./assets/screen-detail.png" width="240" alt="음반 상세와 리뷰" /> | <img src="./assets/screen-collection.png" width="240" alt="컬렉션" /> |
| **포트폴리오** | **AI 대화** | **관심 아티스트** |
| <img src="./assets/screen-portfolio.png" width="240" alt="포트폴리오 리포트" /> | <img src="./assets/screen-ai-chat.png" width="240" alt="AI 대화" /> | <img src="./assets/screen-artists.png" width="240" alt="관심 아티스트 선택" /> |

화면 속 음반과 아티스트는 소개용으로 만든 예시 데이터입니다.

## 🛠 기술 스택

### Frontend (Web)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-v7-CA4245?style=flat&logo=react-router&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

### Mobile (Android)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?style=flat&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-SDK%2057-000020?style=flat&logo=expo&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-v5-FF4154?style=flat&logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-433E38?style=flat)
![Firebase](https://img.shields.io/badge/Firebase%20Cloud%20Messaging-DD2C00?style=flat&logo=firebase&logoColor=white)

### Backend
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F?style=flat&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat&logo=mysql&logoColor=white)
![Swagger](https://img.shields.io/badge/springdoc--openapi-85EA2D?style=flat&logo=swagger&logoColor=black)

### DevOps & Deployment
![AWS EC2](https://img.shields.io/badge/AWS%20EC2-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat&logo=caddy&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-181717?style=flat&logo=github&logoColor=white)

### 상세 기술 스택
| 카테고리 | 기술 | 버전 | 용도 |
|---------|------|------|------|
| **Web** | React + TypeScript | 19 | 웹 UI |
| **Web** | Vite | 8 | 빌드 도구 |
| **Web / App** | Tailwind CSS (앱은 Uniwind) | 4 | 스타일. 웹과 앱이 같은 클래스 이름을 씁니다 |
| **Web** | React Router | 7 | 라우팅 |
| **App** | React Native + Expo | 0.86 / SDK 57 | Android 앱 |
| **App** | Expo Router | 57 | 파일 기반 라우팅 |
| **App** | TanStack Query · Zustand | 5 / 5 | 서버 데이터 캐싱 · 인증 상태 |
| **App** | EAS Build · EAS Update | - | 앱 빌드 · 무빌드 업데이트 배포 |
| **Server** | Java · Spring Boot | 17 / 4.0 | REST API 서버 |
| **Server** | MySQL | 8.4 | 데이터 저장 |
| **Server** | Firebase Admin SDK | 9 | 푸시 알림 발송 |
| **Server** | springdoc-openapi | 3 | API 문서 |
| **Infra** | AWS EC2 · Docker Compose · Caddy | - | 서버 실행 · HTTPS 리버스 프록시 |
| **Infra** | GitHub Actions · GHCR | - | 테스트 · 이미지 빌드 · 배포 |

## 🏗 시스템 아키텍처

### 전체 아키텍처
![DiscPedia 백엔드 시스템 아키텍처](./assets/architecture.png)

### 아키텍처 설명
- **클라이언트**: 웹과 앱이 같은 REST API를 사용합니다. 요청은 HTTPS로 Caddy(리버스 프록시)에 들어와 Spring Boot 서버로 전달됩니다.
- **서버**: Spring Boot가 인증, 음반, AI 추천, 예약 작업(시세 갱신·알림 발송)을 처리합니다.
- **데이터**: MySQL 8.4에 회원, 컬렉션, 리뷰, 시세·평가액 이력, AI 대화·추천, 알림 내역을 저장합니다. 데이터는 Docker 볼륨에 유지됩니다.
- **외부 연동**: Google·Kakao OAuth(로그인), YES24(음반·가격 조회), KOPIS(공연 정보), AI 모델 API(대화·추천), Firebase Cloud Messaging(푸시 알림).

### 배포 아키텍처
- **서버**: main 브랜치에 푸시하면 GitHub Actions가 테스트·빌드한 이미지를 GHCR에 올리고, SSH로 EC2에 접속해 Docker Compose로 교체합니다.
- **웹**: main 브랜치에 머지하면 Vercel이 자동으로 배포합니다.
- **앱**: EAS Build로 빌드해 Google Play에 올립니다. 화면 코드만 바뀐 경우에는 EAS Update로 새 빌드 없이 배포합니다.

## 🔧 주요 기능

| 기능 | 설명 | 웹 | 앱 |
| --- | --- | :---: | :---: |
| 소셜 로그인 | 카카오·구글 계정으로 로그인합니다. 로그인이 만료되면 자동으로 다시 발급받습니다. | ✅ | ✅ |
| 관심 아티스트 | 처음 가입할 때 관심 아티스트를 고르고, My 화면에서 언제든 바꿉니다. | ✅ | ✅ |
| 음반 탐색 | 새로 나온 음반과 중고 거래 음반을 형식·장르로 걸러 보고 검색합니다. | ✅ | ✅ |
| 컬렉션 | 보유 음반과 위시리스트를 기록하고 수정·삭제합니다. | ✅ | ✅ |
| 포트폴리오 | 총 자산 가치, 월별 추이, 장르별 분포를 봅니다. | ✅ | ✅ |
| 리뷰 | 별점과 리뷰를 쓰고 좋아요를 누릅니다. 3명 이상이 신고한 리뷰는 모두에게 숨겨집니다. | ✅ | ✅ |
| 알림 | 신보·예약판매·목표가·시세·좋아요 알림을 받고 종류별로 켜고 끕니다. | ✅ | ✅ (푸시) |
| AI 추천 | 매주 취향에 맞는 음반을 추천받고, 대화로 음반을 찾습니다. | ✅ | ✅ |
| 공연 관람 기록 | 다녀온 공연, 셋리스트, 후기를 기록합니다. | ✅ | - |
| 회원 탈퇴 | My 화면에서 계정과 모든 데이터를 삭제합니다. | ✅ | ✅ |

## 📁 저장소

| 저장소 | 내용 |
| --- | --- |
| [discpedia-frontend](https://github.com/DiscPedia/discpedia-frontend) | 웹 (React) |
| [discpedia-mobile](https://github.com/DiscPedia/discpedia-mobile) | 앱 (React Native · Expo) |
| [discpedia-backend](https://github.com/DiscPedia/discpedia-backend) | 서버 (Spring Boot) · 비공개 |

## 👥 팀

| <img src="https://github.com/TimeLauncher.png" width="100" alt="" /> | <img src="https://github.com/RoundTable02.png" width="100" alt="" /> | <img src="https://github.com/KIM-korea.png" width="100" alt="" /> | <img src="https://github.com/evan7484.png" width="100" alt="" /> |
| :---: | :---: | :---: | :---: |
| **전건호** | **최원탁** | **김도현** | **최준서** |
| [@TimeLauncher](https://github.com/TimeLauncher) | [@RoundTable02](https://github.com/RoundTable02) | [@KIM-korea](https://github.com/KIM-korea) | [@evan7484](https://github.com/evan7484) |
| PM | 서버 · 인프라 | 웹 · 서버 | 웹 · 앱 |
