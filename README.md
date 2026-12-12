# alpacaV2.1

Spring Boot와 PostgreSQL 연동을 실험한 Alpaca 후속 개발 프로젝트입니다.

## 프로젝트 소개

기존 JSP·Servlet 기반 프로젝트와 달리 Spring Boot 및 Maven 기반의 초기 애플리케이션 구성을 시도한 저장소입니다.
현재 소스는 애플리케이션 진입점, 루트 요청 처리, 테스트 코드 및 빌드 설정으로 구성되어 있습니다.
기존 게시판과 회원 기능을 모두 Spring Boot로 이전한 버전은 아닙니다.

## 개발 환경

아래 버전은 현재 저장소의 [pom.xml](pom.xml)에 선언된 값입니다.

| 항목 | 버전 또는 구성 |
|---|---|
| Java | 17 |
| Spring Boot | 3.0.4 |
| PostgreSQL JDBC 드라이버 | 42.6.0 |
| 빌드 | Maven, Maven Wrapper |
| 애플리케이션 버전 | 0.0.1-SNAPSHOT |

Spring Boot Web, Test, DevTools 의존성이 선언되어 있습니다.
위 버전은 당시 설정을 보존하기 위한 기록이며 최신 버전이나 운영 환경 권장 구성이라는 의미가 아닙니다.

## 현재 구현 범위

| 경로 | 역할 |
|---|---|
| [Application.java](src/main/java/com/example/alpacaV21/Application.java) | 애플리케이션 진입점과 `/` 요청 매핑 |
| [application.properties](src/main/resources/application.properties) | 애플리케이션 설정 파일 |
| [ApplicationTests.java](src/test/java/com/example/alpacaV21/ApplicationTests.java) | 테스트 및 DB 연결 확인 코드 |
| [pom.xml](pom.xml) | Maven 빌드와 의존성 설정 |

기존 버전의 회원·게시글·댓글 서비스, DAO 및 JSP 화면을 이전한 구조는 현재 저장소에서 확인되지 않았습니다.
DB 드라이버 및 연결 테스트 코드의 존재가 실제 DB 연결 성공을 입증하는 것은 아닙니다.

## 실행 및 검증 상태

Java 17과 Maven Wrapper 구성이 존재합니다. 실행을 시도하기 전에 Wrapper의 다운로드 설정,
의존성, DB 연결 코드 및 로컬 테스트 환경을 확인해야 합니다.

2026-12-12 문서 정리에서는 소스와 Maven 설정을 정적으로 확인했습니다.
빌드, 테스트, DB 연결 및 HTTP 실행은 다시 수행하지 않았습니다.
완성된 서비스가 아닌 초기 개발 실험으로 보존합니다.
기존 의존성의 보안 및 호환성 검토 없이 운영 서비스로 배포하는 것을 권장하지 않습니다.

## 개발 과정

| 프로젝트 | 개발 내용 |
|---|---|
| [alpaca](https://github.com/testkkj/alpaca) | JSP 중심의 초기 Model 1 구현 |
| [alpacaV2](https://github.com/testkkj/alpacaV2) | Servlet 기반 MVC 구조 개선 시도 |
| **alpacaV2.1 (현재)** | Spring Boot 기반 초기 구성과 DB 연동 실험 |

## 이용 조건

별도의 공개 사용 라이선스가 지정되어 있지 않습니다.
