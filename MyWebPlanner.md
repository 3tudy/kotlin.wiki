# MyWebPlanner(가제)

## 개인 웹 플래너

### 기능

1. 로그인(여러 로그인 방식을 채택할 수 있도록)
    - 웹 서비스에서 자체 로그인 기능 제공
    - 여러 OAuth2 방식의 소셜 로그인 사용해보기 (구글, 깃헙, 네이버, 카카오 등)
2. 캘린더 뷰와 같은 일정을 계획하는 데 도움이 될 수 있는 UI/UX 제공
    - 연간 플랜
    - 월간 플랜
    - 주간 플랜 -> 강의 계획표 or etc
    - 일간 플랜 -> 24시간 나눈다. -> 파이 그래프 or etc
3. 타인과의 일정 공유
    - 관련 API 사용해보기 (구글 캘린더 API나 메시지 API등)
4. 그룹 생성 및 관리 기능
    - 그룹의 플랜 관리할 때 -> 관리자 1명만 권한 or not -> consistency
    - 정보, 행사 공유 -> 괸련 API 찾아보기(onoffmix, festa.io ..)
    - 로드맵 등
5. 구글 캘린더, 프로젝트 관리 -> Jira, Youtrack, github 등 - 참고
6. 히스토리

### 컴포넌트

#### 프록시
    - nginx or apache

#### 프론트엔드
    - ???

#### 백엔드
    - Spring Framework -> Spring Boot Migration
    - kotlin
    - kotest
    - user info - MySQL
    - logging - mongoDB

#### DBCP
    - apache Commons DBCP
    - Hikari
