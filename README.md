# 🧳 MIWU — 지역 기반 여행지·맛집 추천 웹 서비스

> 전국 17개 광역시·도의 **인기 관광지와 맛집 정보**를 한곳에서 확인하고, 지역·테마·키워드로 검색할 수 있는 여행 추천 웹 애플리케이션입니다.
> 2023년 오픈소스 개발 프로젝트(`opensource-develop-project-2023/miwu`) 팀 프로젝트입니다.

<br>

## 📌 목차
1. [프로젝트 개요](#-프로젝트-개요)
2. [주요 기능](#-주요-기능)
3. [기술 스택](#-기술-스택)
4. [시스템 아키텍처](#-시스템-아키텍처)
5. [데이터 수집 파이프라인](#-데이터-수집-파이프라인)
6. [API 명세](#-api-명세)
7. [DB 설계](#-db-설계)
8. [프로젝트 구조](#-프로젝트-구조)
9. [실행 방법](#-실행-방법)
10. [팀 구성 및 역할](#-팀-구성-및-역할)
11. [개선 과제](#-개선-과제)

<br>

## 📖 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | MIWU (여행 추천 웹 애플리케이션) |
| 개발 기간 | 2023.09 ~ 2023.12 |
| 개발 인원 | 4명 |
| 형태 | React SPA + Spring Boot REST API + MySQL |

여행지를 고를 때 사람들은 보통 "어느 지역에 가서 → 무엇을 보고 → 무엇을 먹을지"를 여러 사이트에서 따로 찾습니다.
MIWU는 **한국관광 데이터랩의 지역별 인기 관광지 데이터(CSV)**, **크롤링으로 수집한 관광지 이미지·태그와 지역별 맛집 정보**를 하나의 DB로 합쳤습니다.
그래서 **지역별·테마별 탐색과 통합 검색**을 한 화면에서 할 수 있습니다.

<br>

## ✨ 주요 기능

### 1. 지역별 여행 정보
- 전국 **17개 광역시·도** 페이지 제공 (서울, 경기, 인천, 부산, 제주 등)
- 지역별 **인기 관광지 TOP 10**(이미지 3장, 태그 포함) 카드 슬라이더
- 지역별 **맛집 목록** (가게 이름, 주소, 업종, 대표 이미지)

### 2. 테마별 추천
- `문화관광`, `자연관광`, `역사관광`, `레저스포츠` 4개 카테고리별 대표 관광지 3곳씩 추천

### 3. 통합 검색
- 검색 범위 선택: `전체` / `지역` / `관광지명` / `태그` / `맛집`
- 관광지(img 테이블)와 맛집(restaurant 테이블)을 `LIKE` 검색해 결과를 합쳐서 반환

### 4. AI 여행 가이드
- ChatGPT API에 "`{지역} 여행지 추천해줘`"를 요청하고, 응답을 `{name, summary}` 형식으로 파싱해 제공

### 5. 회원 기능
- 회원가입(아이디 중복 확인), 로그인/로그아웃
- 아이디 찾기(이름 기반), 비밀번호 찾기(힌트 질문·답변 기반)
- 마이페이지: 개인정보 조회, 비밀번호 변경, 비밀번호 힌트 변경

<br>

## 🛠 기술 스택

### Backend
| 분류 | 기술 |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.1.3, Spring Web, Spring Data JPA |
| Database | MySQL (mysql-connector-j) |
| Crawling | Selenium 4.15 (Headless Chrome), Jsoup 1.16 |
| Data | OpenCSV 5.8, org.json |
| AI | ChatGPT Java SDK (`com.github.plexpt:chatgpt` 4.0.1) |
| Etc | Lombok, Gradle |

### Frontend
| 분류 | 기술 |
| --- | --- |
| Library | React 18, React Router v6 |
| HTTP | Axios, http-proxy-middleware (`/api` → `localhost:8080`) |
| UI | React-Bootstrap, Bootstrap 5, SCSS, react-slick, react-icons |
| Map | react-kakao-maps-sdk |

<br>

## 🏗 시스템 아키텍처

```mermaid
flowchart LR
    U["사용자 브라우저"] --> FE["React SPA (localhost:3000)"]
    FE -- "axios /api/*" --> PX["setupProxy (pathRewrite)"]
    PX --> BE["Spring Boot REST API (localhost:8080)"]
    BE --> DB[("MySQL: contents")]
    BE --> GPT["OpenAI ChatGPT API"]
    subgraph "데이터 수집 (관리자 호출)"
        CSV["지역별 관광지 CSV"] --> BE
        BE -- "Selenium / Jsoup" --> WEB["대한민국 구석구석 · Google 이미지 · 네이버 지도"]
    end
```

- 프론트엔드는 `/api` prefix로 요청하고, `setupProxy.js`가 prefix를 제거한 뒤 Spring 서버로 전달합니다.
- 백엔드는 `Controller → Service → Repository(JPA) → MySQL` 계층 구조입니다.

<br>

## 🔄 데이터 수집 파이프라인

서비스 화면은 **미리 DB에 저장한 데이터만 조회**합니다. 그래서 조회 속도가 빠르고, 외부 사이트에 요청을 반복해서 보내지 않습니다. 데이터 적재는 별도 API로 실행합니다.

### ① 관광지 데이터 적재 — `GET /destination/{location}`
```
지역별 CSV (csv/{지역}.csv)
  └─ CsvService(OpenCSV)로 파싱 → 지역별 상위 30개
       └─ CrawlingService
            ├─ 대한민국 구석구석(visitkorea) 검색 결과에서 관광지 태그 추출 (Selenium)
            └─ Google 이미지 검색에서 대표 이미지 URL 3개 추출 (Jsoup)
       └─ Destination + Img 엔티티로 MySQL 저장
```
- CSV 컬럼: `순위, 광역시/도, 시/군/구, 관광지명, 도로명주소, 중분류, 소분류, 검색건수`

### ② 맛집 데이터 적재 — `GET /restaurant`
```
17개 광역시/도 목록 순회
  └─ RestaurantService
       └─ 네이버 모바일 지도 "{지역} 맛집" 검색 (Selenium Headless Chrome)
            └─ 지역당 최대 50개: 가게 이름 / 도로명주소 / 업종 / 대표 이미지
  └─ 이미지가 있는 데이터만 Restaurant 엔티티로 저장
```

<br>

## 📡 API 명세

> 프론트엔드에서는 `/api` prefix를 붙여 호출합니다. (예: `/api/img/top10/서울특별시`)

### 여행지 / 맛집
| Method | URL | 설명 |
| --- | --- | --- |
| GET | `/destination/{location}` | (적재) CSV + 크롤링 → 관광지·이미지 DB 저장 |
| GET | `/img/top10/{location}` | 지역별 인기 관광지 상위 10개 |
| GET | `/img/detail/{location}` | 지역별 관광지 전체 |
| GET | `/img/categorytop3` | 테마(4개 카테고리)별 관광지 3개씩 |
| GET | `/restaurant` | (적재) 17개 지역 맛집 크롤링 → DB 저장 |
| GET | `/restaurant/{roadAdress}` | 지역별 맛집 목록 (예: `/restaurant/부산광역시`) |
| GET | `/search?keyword=&searchType=` | 통합 검색 (`all`, `region`, `destination`, `tag`, `restaurant`) |
| GET | `/guide/{location}` | ChatGPT 기반 지역 여행지 추천 |

### 회원
| Method | URL | 설명 |
| --- | --- | --- |
| POST | `/register` | 회원가입 |
| POST | `/checkIdDuplicate` | 아이디 중복 확인 |
| POST | `/login` | 로그인 |
| POST | `/find_id` | 이름으로 아이디 찾기 |
| POST | `/find_pw` | 힌트 질문/답변으로 비밀번호 찾기 |
| POST | `/privacy_read` | 개인정보 조회 |
| POST | `/change_pw` | 비밀번호 변경 |
| POST | `/change_hint` | 비밀번호 힌트 변경 |

<br>

## 🗄 DB 설계

```mermaid
erDiagram
    DESTINATION ||--o{ IMG : "dest_name"
    DESTINATION {
        Long id PK
        String rank_number
        String adress1 "광역시/도"
        String adress2 "시/군/구"
        String dest_name "관광지명"
        String road_adress
        String m_category "중분류"
        String s_category "소분류"
        String search_number "검색건수"
    }
    IMG {
        Long id PK
        String dest_name
        String adress1
        String m_category
        String url1
        String url2
        String url3
        String tag
    }
    RESTAURANT {
        Long id PK
        String adress1 "광역시/도"
        String r_name
        String r_adress
        String r_category
        String r_imgUrl
    }
    USER_INFO {
        Long id PK
        String user_id
        String user_name
        String password
        String question
        String answer
    }
```

- `img` 테이블에 `adress1`, `m_category`를 함께 저장했습니다. 그래서 지역별·카테고리별 조회를 JOIN 없이 Spring Data JPA 메서드 쿼리(`findByAdress1`, `findByMcategory`)로 처리합니다.
- 통합 검색은 `@Query(nativeQuery = true)`로 여러 컬럼을 `LIKE CONCAT('%', :value, '%')`로 조회합니다.

<br>

## 📂 프로젝트 구조

```
miwu/miwu/demo
├── build.gradle
├── csv/                              # 지역별 인기 관광지 원본 데이터 (17개 지역 + 전국)
└── src/main
    ├── java/com/miwu/demo
    │   ├── DemoApplication.java
    │   ├── config/WebMvcConfig.java  # CORS 설정
    │   ├── controller/               # REST API (관광지, 맛집, 검색, 가이드, 회원)
    │   ├── service/                  # CsvService, CrawlingService, RestaurantService
    │   ├── entity/                   # Destination, Img, Restaurant, UserInfo
    │   └── repository/               # Spring Data JPA Repository
    ├── resources/application.properties
    └── front_end/                    # React 프로젝트
        ├── public/img/               # 지역 대표 이미지
        └── src
            ├── App.js                # 라우팅
            ├── setupProxy.js         # /api 프록시
            ├── components
            │   ├── area/             # 17개 지역 페이지 (관광지 des / 맛집 res)
            │   ├── page/             # Home, Local, Theme, Login, Register, MyPage ...
            │   ├── search/           # 통합 검색
            │   └── spotList/         # 카드 슬라이더
            └── scss/
```

<br>

## 🚀 실행 방법

### 사전 준비
- JDK 17, Node.js, MySQL 8.x, Chrome + ChromeDriver (데이터 적재 시)

### 1. DB 생성
```sql
CREATE DATABASE contents DEFAULT CHARACTER SET utf8mb4;
```

### 2. 백엔드 설정 및 실행
`src/main/resources/application.properties`
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/contents?useSSL=false&useUnicode=true&serverTimezone=Asia/Seoul
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
```
```bash
cd miwu/miwu/demo
./gradlew bootRun
```
> ChatGPT 가이드 기능은 OpenAI API Key가 필요합니다. 크롤링 기능을 쓰려면 `CrawlingService`, `RestaurantService`의 `WEB_DRIVER_PATH`를 로컬 ChromeDriver 경로로 바꿔야 합니다.

### 3. 프론트엔드 실행
```bash
cd miwu/miwu/demo/src/main/front_end
npm install
npm start      # http://localhost:3000
```

### 4. 초기 데이터 적재 (최초 1회)
```
GET http://localhost:8080/destination/서울   # 지역별 CSV 파일명 기준
GET http://localhost:8080/restaurant          # 17개 지역 맛집 일괄 수집
```

<br>

## 👥 팀 구성 및 역할

| 담당 | 주요 작업 |
| --- | --- |
| **전종영** ([@jongyoung3](https://github.com/jongyoung3)) | **백엔드 · 데이터** — 지역별 CSV를 DB 테이블로 적재하고 통합 구조로 리팩터링, 관광지 이미지·태그 연동, 네이버 지도 맛집 크롤러(Selenium) 개발, 맛집·관광지 엔티티/Repository 설계, 지역별 TOP10·카테고리별 TOP3·지역별 맛집 조회 API 개발, bootJar 배포 설정 |
| [@kookyungseon](https://github.com/kookyungseon) | 백엔드 · 프론트엔드 개발 |
| [@Lunarian0928](https://github.com/Lunarian0928) | 프론트엔드 · 회원 기능 개발 |
| [@YOON331](https://github.com/YOON331) | 개발 참여 |

<details>
<summary>전종영 주요 커밋 이력</summary>

| 날짜 | 내용 |
| --- | --- |
| 2023.09.26 | Destination 엔티티 컬럼명 정비 (`search_number`) |
| 2023.10.01 | 지역별 CSV → 테이블 생성 기능 구현, 이후 `destination` 단일 테이블로 통합 |
| 2023.10.02 | 지역별로 나뉘어 있던 컨트롤러를 하나로 합쳐 코드 간결화 (224줄 → 56줄) |
| 2023.10.05 | DB 접속 정보 파일 `.gitignore` 처리 |
| 2023.10.09 ~ 11.08 | 네이버 지도 맛집 크롤링 구현 (Selenium Headless, XPath 기반 50건 수집) |
| 2023.11.09 ~ 11.16 | 맛집 DB 연동, `Restaurant` 엔티티/Repository 작성, 지역별 맛집 조회 API |
| 2023.11.14 | 17개 지역 CSV 추가 및 파일명 한글화 |
| 2023.11.16 | 지역별 관광지 전체 조회 API, `img` 테이블에 `adress1` 컬럼 추가 |
| 2023.11.17 | 지역별 관광지 TOP 10 API |
| 2023.11.21 ~ 11.22 | 전국 CSV 추가, 카테고리별 TOP 3 API |
| 2023.11.28 ~ 12.05 | 배포용 `bootJar` 설정 및 Gradle 경로 정비, 프론트엔드 리소스 정리 |

</details>

<br>

## 🔧 개선 과제

프로젝트를 돌아보며 정리한 개선 과제입니다.

- **보안**: 비밀번호를 평문으로 저장하고 조회하고 있음 → BCrypt 해싱, Spring Security/JWT 기반 인증으로 전환 필요. API Key·DB 비밀번호는 환경 변수로 분리
- **크롤링 안정성**: XPath·CSS class에 의존해 사이트 구조가 바뀌면 동작하지 않음 → 공공데이터포털/한국관광공사 TourAPI 같은 공식 API로 전환
- **적재 API 분리**: `GET` 요청이 데이터 삭제·적재를 함께 수행함 → 관리자 전용 `POST` 또는 스케줄러(`@Scheduled`)로 분리
- **요청 DTO 정비**: 일부 API가 JSON을 문자열 split으로 파싱함 → `@RequestBody` DTO와 Validation 적용
- **환경 의존성 제거**: ChromeDriver 경로가 하드코딩돼 있음 → 설정 파일·WebDriverManager로 관리
