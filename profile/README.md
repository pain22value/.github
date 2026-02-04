
![Build Status](https://img.shields.io/badge/status-developing-blue)

# ✨ TRUVE

## 📝 Introduction

kt cloud TECH UP 1기 실무 통합 프로젝트 5팀 오!예! 개발 그룹 Organization입니다.

뮤지컬 팬덤을 위한 공정 티켓팅과 멤버십 기반 라이브 채팅을 구현합니다.

초단기 피크 트래픽 제어, 부정행위(매크로, 봇, 도배) 탐지 및 억제, 정책·로그·모니터링 포함을 목표로 하고 있습니다.

<br>

## 🛠 Tech Stack

*Frontend*: 
![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![React Query](https://img.shields.io/badge/-React%20Query-FF4154?style=for-the-badge&logo=react%20query&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white&style=for-the-badge)

*Backend*: 
![Spring Boot](https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) 
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) 
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-000?style=for-the-badge&logo=apachekafka)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)

*Common*: 
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)

<br>

## 📂 Repository Overview

| Repository | Description | Part |
| :--- | :--- | :--- |
| [`front`](https://github.com/pain22value/front) | 사용자 인터페이스 및 클라이언트 로직 | Frontend |
| [`auth-server`](https://github.com/pain22value/auth-server) | OAuth2 & JWT 기반 통합 인증 및 권한 관리 서버 | Backend |
| [`payment-server`](https://github.com/pain22value/payment-server) | 외부 결제 API 연동 및 결제 트랜잭션 무결성 관리 서버 | Backend |

<br>

## 🏗️ System Architecture

< 추후 추가 예정 >

<br>

## 🤝 Collaboration Guide

### Git Flow

- **main**: 현재 배포 버전
- **dev**: 다음 배포 버전 개발 진행
- **feat**: 각 기능 별 개발 진행
- **hotfix**: 버그 수정

모든 작업 브랜치는 최신 상태의 `dev`에서 생성하며 작업 완료 후 `dev`로 병합합니다. 


### Branch Naming

**형식**: `TYPE/#ID-작업내용`

사전에 생성 및 할당된 Notion 티켓 ID를 기반으로 생성합니다.

### Commit & PR

**형식**: `TYPE(Scope): 작업내용`

1. **사전 테스트**: PR을 올리기 전, 전체 테스트 코드를 실행하여 영향도 파악
2. **PR 생성**: 형식과 템플릿에 맞춰서 작성
3. **코드 리뷰**: 1명 이상의 승인을 받은 후 머지, 즉각 반영이 필요한 경우 Slack에 사유 작성
4. **머지**: 'Squash and merge` 후 작업 브랜치 삭제

< PR Template >

```
## 변경 사항

추가/변경 사항과 사유를 작성해 주세요.

- [ ] 전체 테스트 코드 성공 여부

## 관련 이슈

- Notion Ticket: #

## 참고사항 (선택)
```

<br>

## 👥 Team

### 🎨 Frontend

|<img src="https://github.com/Young-Jun-Park18.png" width="80">|<img src="https://github.com/dpwls4052.png" width="80">|
|:---:|:---:|
|[박영준](https://github.com/Young-Jun-Park18)|[배예진](https://github.com/dpwls4052)|

### ⚙️ Backend

|<img src="https://github.com/l-lyun.png" width="80">|<img src="https://github.com/YeKim1.png" width="80">|<img src="https://github.com/seungh22.png" width="80">|
|:---:|:---:|:---:|
|[김도현](https://github.com/l-lyun)|[김예은](https://github.com/YeKim1)|[양승희](https://github.com/seungh22)|

### ⚡ Full-Stack

|<img src="https://github.com/youserstack.png" width="80">|
|:---:|
|[한성우](https://github.com/youserstack)|

