# have-a-meal 서버

have-a-meal은 교내 식당의 종이 식권을 모바일 식권으로 바꾸기 위해 만든 팀 프로젝트입니다. 점심시간대에 식권 구매가 두 대의 키오스크에 몰리면서 대기 줄이 길어졌고, 종이 식권은 분실하거나 보유 수량을 확인하기 불편했습니다. 앱에서 식권을 구매하고 보유 수량을 확인한 뒤 QR 코드로 사용할 수 있도록 백엔드 API를 구현했습니다.

## 서비스 구성

```mermaid
flowchart LR
    Client["클라이언트"] -->|REST API| API["have-a-meal 서버"]
    API -->|회원·결제·식권·식단 데이터| DB["MySQL"]
    API -->|QR 토큰과 이메일 인증 데이터| Redis["Redis"]
    API -->|결제 검증| Payment["PortOne"]
    API -->|개인정보 암호화 키 발급·조회| KMS["별도 키 관리 서비스"]
```

- **서버** — Java 17, Spring Boot 3.1.10, Gradle
- **데이터** — MyBatis, MySQL, Redis
- **연동 및 도구** — PortOne, ZXing, Apache POI, Springdoc OpenAPI

## 식권 처리 흐름

1. 서버가 식권 구매 요청을 받아 결제 정보를 저장합니다. 결제 검증이 성공하면 결제 내역을 바탕으로 식권을 발급합니다.
2. 사용자는 보유 식권 목록이나 수량을 조회합니다. QR 생성을 요청하면 서버가 대상 식권의 토큰을 만들어 Redis에 저장하고 QR 이미지로 반환합니다.
3. QR 사용 요청이 들어오면 서버가 토큰을 검증하고 Redis에 저장한 토큰과 대조합니다. 일치하면 DB에 식권 사용 결과를 반영합니다.

## 주요 기능과 코드

| 기능 | 구현 내용 |
| --- | --- |
| 결제 | 식권 가격 조회, 구매 요청, PortOne 결제 검증, 거래 내역 조회 |
| 식권 | 결제 검증 후 발급, 보유 목록·수량 조회, QR 생성·재생성·사용 처리 |
| 회원 | 회원 등록·조회, 로그인, 이메일 인증, 개인정보 암호화와 키 관리 서비스 연동 |
| 식단 | 식단 엑셀 읽기 및 저장, 날짜별 식단 조회 |

기능별 코드는 `src/main/java/team/gwon/haveameal` 아래의 `payment`, `ticket`, `member`, `excelextract` 패키지에서 볼 수 있습니다. MyBatis SQL은 `src/main/resources/mapper`에 있습니다.

## 로컬 실행 준비

Java 17과 Gradle Wrapper를 사용합니다. 애플리케이션을 실행하려면 MySQL 스키마와 Redis, JWT 서명 설정을 준비하고 기능에 따라 PortOne, SMTP, 네이버 API, 별도 키 관리 서비스 설정도 연결해야 합니다. 실행에 필요한 설정 파일과 DB 스키마는 현재 저장소에 포함되어 있지 않으며, 외부 연동을 포함한 로컬 실행은 아직 확인하지 않았습니다.

설정을 준비한 뒤 저장소 루트에서 실행합니다.

```bash
./gradlew bootRun
```

이 문서는 서버 저장소의 `tmp` 브랜치에 있는 구현을 기준으로 합니다.
