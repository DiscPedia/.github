# DiscPedia

> 건국대 컴퓨터공학부 2026년 2학기 졸업프로젝트2 과목의 결과물임

**음반을 모으는 사람을 위한 컬렉션 기록 서비스**입니다.
가지고 있는 LP와 CD를 정리하고, 지금 얼마의 가치인지, 좋아하는 아티스트가 새 음반을 냈는지 한곳에서 확인할 수 있습니다.

- 웹: https://discpedia-frontend.vercel.app
- Android 앱: Google Play 비공개 테스트 준비 중

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 컬렉션 | 보유 음반과 위시리스트를 나눠 기록합니다. 구매가·상태·구입처·메모를 함께 남깁니다. |
| 포트폴리오 | 컬렉션의 총 가치와 전월 대비 변화, 월별 가치 추이, 장르별 분포를 보여 줍니다. 시세는 매일 갱신됩니다. |
| 음반 탐색 | 새로 나온 음반과 중고 거래 음반을 둘러보고, 검색해서 상세 정보와 가격을 확인합니다. |
| 리뷰 | 음반에 별점과 리뷰를 남기고 다른 사람의 리뷰에 좋아요를 누릅니다. 부적절한 리뷰는 신고할 수 있습니다. |
| 알림 | 관심 아티스트의 신보·예약판매, 위시리스트 목표가 도달, 시세 변동을 앱 푸시로 알려 줍니다. |
| AI 추천 | 내 컬렉션과 리뷰를 바탕으로 음반을 추천받고, 대화로 원하는 음반을 찾습니다. |
| 공연 관람 기록 | 다녀온 공연과 셋리스트, 후기를 기록합니다. (웹) |

## 시스템 아키텍처

![DiscPedia 백엔드 시스템 아키텍처](./assets/architecture.png)

- 웹과 앱은 같은 REST API를 사용합니다. 요청은 Caddy(리버스 프록시)를 거쳐 Spring Boot 서버로 들어갑니다.
- 서버와 MySQL은 AWS EC2 한 대에서 Docker Compose로 실행합니다.
- main 브랜치에 푸시하면 GitHub Actions가 테스트·빌드한 이미지를 GHCR에 올리고 SSH로 배포합니다.
- 외부 연동: Google·Kakao OAuth(로그인), YES24(음반·가격), KOPIS(공연 정보), AI 모델 API(대화·추천), Firebase Cloud Messaging(푸시).

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| 웹 | React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7 · Vercel 배포 |
| 앱 | React Native 0.86, Expo SDK 57, Expo Router, Uniwind(Tailwind CSS 4), TanStack Query, Zustand · EAS Build / EAS Update |
| 서버 | Java 17, Spring Boot 4, MySQL 8.4, Firebase Admin SDK, springdoc-openapi |
| 인프라 | AWS EC2, Docker Compose, Caddy, GitHub Actions, GHCR |

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [discpedia-frontend](https://github.com/DiscPedia/discpedia-frontend) | 웹 (React) |
| [discpedia-mobile](https://github.com/DiscPedia/discpedia-mobile) | 앱 (React Native · Expo) |
| [discpedia-backend](https://github.com/DiscPedia/discpedia-backend) | 서버 (Spring Boot) · 비공개 |
