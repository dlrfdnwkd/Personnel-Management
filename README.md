<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="인사 관리 프로그램. 사원, 부서, 프로젝트, 퇴직자 관리. Java · Swing · MySQL" width="100%">
</picture>

# 인사 관리 프로그램

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Swing](https://img.shields.io/badge/Swing-4B5563?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

사원, 부서, 프로젝트, 퇴직자를 관리하는 데스크톱 프로그램입니다. 2018년 10월에 Java Swing과 JDBC로 혼자 만들었습니다.

## 할 수 있는 일

| 메뉴 | 기능 |
|---|---|
| 인사 관리 | 인원 현황, 사원 목록, 사원 등록, 찾기 |
| 부서 관리 | 부서 목록, 추가, 찾기 |
| 프로젝트 | 프로젝트 목록, 추가, 찾기 |
| 퇴직 관리 | 퇴직 목록, 퇴직 처리, 찾기 |
| 시스템 | 로그인, 사용자 관리, 추가 |

목록은 엑셀 파일로 저장할 수 있습니다.

## 구조
화면과 DB 코드를 나눴습니다.

| 파일 | 하는 일 |
|---|---|
| `Login`, `Home`, `Menu` | 로그인, 첫 화면, 메뉴 |
| `*Management`, `*Search`, `Personnel`, `UserSystem` | 기능별 화면 |
| `*DAO` | DB에서 읽고 쓰기 |
| `Employee`, `Department`, `Project`, `Retirement`, `User` | 데이터 |

## 실행하려면
- MySQL에 `company` 데이터베이스와 `employee`, `department`, `project`, `retirement`, `user` 테이블이 필요합니다. **테이블을 만드는 SQL은 저장소에 없어서** `*DAO.java`의 쿼리를 보고 만들어야 합니다.
- 접속 정보는 `*DAO.java`에서 자신의 환경에 맞게 바꿉니다.
- MySQL JDBC 드라이버와 Apache POI를 클래스패스에 넣습니다.
- 소스는 패키지 선언에 맞게 `controller`, `model` 폴더로 나눕니다. 저장소에는 모두 맨 위에 있습니다.
- 엑셀 저장 경로와 그림 경로는 만든 PC에 맞춰져 있으므로 코드에서 바꿉니다.
