![Step-up Backend — Servlet과 JSP에서 Spring MVC와 Thymeleaf로, JDBC에서 Spring Data JPA로 전환하고 Flyway로 스키마 관리](docs/images/migration.svg)

**개인 프로젝트**　·　2026.04 Servlet·JSP 구현　·　2026.08 Spring Boot 전환

**Step-up Backend**는 Servlet과 JSP로 만든 Java 게시판을 Spring Boot로 옮긴 프로젝트입니다. 세션 로그인, 공지 고정, 작성자 권한을 유지하면서 게시글 조회와 수정 규칙을 서비스 계층에 모았습니다.

[전환 과정](#전환-과정)　·　[공지와 검색](#공지와-검색)　·　[작성자 권한](#작성자-권한)　·　[검증 결과](#검증-결과)　·　[로컬 실행](#로컬-실행)

## 전환 과정

목록을 요청하면 `BoardController`가 검색 조건과 페이지 번호를 받습니다. `BoardService`는 공지와 일반글을 구분하고, `BoardRepository`가 각각의 조건으로 MySQL을 조회합니다. 결과는 Thymeleaf가 HTML로 렌더링합니다.

<details>
<summary><b>전환 전후 소스 코드 비교</b></summary>

| 역할 | 전환 전 | 전환 후 |
| --- | --- | --- |
| 목록 요청 | [BoardListServlet](BackendMaster/src/legacy/java/com/stepupbackend/servlet/BoardListServlet.java) | [BoardController](BackendMaster/src/main/java/com/stepupbackend/controller/BoardController.java) → [BoardService](BackendMaster/src/main/java/com/stepupbackend/service/BoardService.java) |
| 화면 | [JSP](BackendMaster/src/legacy/webapp/board.jsp) | [Thymeleaf](BackendMaster/src/main/resources/templates/boards/list.html) |
| 데이터 조회 | [JDBC · BoardDAO](BackendMaster/src/legacy/java/com/stepupbackend/dao/BoardDAO.java) | [Spring Data JPA · BoardRepository](BackendMaster/src/main/java/com/stepupbackend/repository/BoardRepository.java) |
| DB 초기화 | [init.sql](BackendMaster/src/legacy/sql/init.sql) | [Flyway V1](BackendMaster/src/main/resources/db/migration/V1__create_initial_schema.sql) |
| 인증 | 서블릿에서 세션 처리 | [Spring Security 폼 로그인](BackendMaster/src/main/java/com/stepupbackend/security/SecurityConfig.java)과 HTTP 세션 |

기존 코드는 `BackendMaster/src/legacy`에 보관합니다. 실행 JAR에는 Spring Boot 구현만 포함됩니다. 새 데이터베이스에서는 Flyway가 스키마를 만들고 초기 공지 두 건을 등록합니다.

</details>

[전환 전 기능 명세](docs/spring-boot-migration-baseline.md) · [아키텍처](docs/architecture.md) · [데이터 모델](docs/database.md)

## 공지와 검색

**한 페이지에 일반글 10개를 보여줄 때 공지가 3개라면 몇 개의 글이 보일까요?**

첫 페이지에는 총 13개가 보입니다. 공지를 따로 조회하기 때문에 일반글 10개가 그대로 남습니다. 분류와 검색 조건도 일반글에만 적용합니다.

![실제 제목 검색 결과. 상단 공지 3개와 제목에 ‘검색’이 들어간 일반글 3개](docs/images/search.png)

위 화면에서는 제목에 ‘검색’이 들어간 일반글 3개가 공지 3개 아래에 표시됩니다. 시연을 위해 기본 공지 2개에 공지 1개와 일반글 12개를 추가했습니다.

<details>
<summary><b>첫 페이지와 둘째 페이지 비교</b></summary>

| 1페이지 · 공지 3개와 일반글 10개 | 2페이지 · 공지 3개와 일반글 2개 |
| --- | --- |
| ![첫 페이지에 고정 공지와 일반글 10개](docs/images/board.png) | ![둘째 페이지에 같은 공지와 남은 일반글 2개](docs/images/page2.png) |

</details>

<details>
<summary><b>로그인과 새 글 작성 화면</b></summary>

![세션 로그인 화면](docs/images/login.png)

![학습 분류에서 새 글 작성](docs/images/editor.png)

</details>

[공지와 일반글 분리](BackendMaster/src/main/java/com/stepupbackend/service/BoardService.java) · [제목·내용·작성자 검색](BackendMaster/src/main/java/com/stepupbackend/repository/BoardRepository.java)

## 작성자 권한

같은 글을 두 계정으로 열었습니다. 왼쪽의 글 작성자에게만 수정·삭제 버튼이 보입니다. 두 회원 모두 자신이 쓴 댓글 옆에서만 댓글 삭제 버튼을 볼 수 있습니다.

| 글 작성자 · woojin | 다른 회원 · sora |
| --- | --- |
| ![게시글 작성자 화면에 수정과 삭제 버튼 표시](docs/images/author.png) | ![다른 회원에게는 본인의 댓글 삭제 버튼만 표시](docs/images/reader.png) |

- **조회수**　새 글을 작성자가 다시 열었을 때는 0이었고, 다른 회원이 처음 열었을 때 1로 올랐습니다.
- **권한 검사**　서비스가 게시글 작성자와 요청자를 비교합니다. MockMvc 테스트에서는 서비스에서 권한 예외가 발생했을 때 수정·삭제 요청이 모두 HTTP 403으로 처리되는지 확인했습니다.

[게시글 서비스](BackendMaster/src/main/java/com/stepupbackend/service/BoardService.java) · [댓글 서비스](BackendMaster/src/main/java/com/stepupbackend/service/CommentService.java) · [수정·삭제 요청 테스트](BackendMaster/src/test/java/com/stepupbackend/controller/BoardControllerWebMvcTest.java) · [인증 설계](docs/authentication.md)

## 검증 결과

Java 17, Spring Boot 3.4.13, Docker MySQL 8.4.4 환경에서 `mvn package`를 실행했습니다. MySQL 통합 테스트를 포함해 **17개가 모두 통과**했습니다.

![단위 10개, 웹 6개, MySQL 통합 1개 통과. 공지 3건은 고정되고 첫 페이지, 둘째 페이지, 제목 검색에 각각 일반글 10건, 2건, 3건 표시](docs/images/test-report.svg)

| 범위 | 통과 | 확인한 동작 |
| --- | ---: | --- |
| 단위 | 10 | [회원 가입](BackendMaster/src/test/java/com/stepupbackend/service/MemberServiceTest.java), 비밀번호 해시, [페이지 계산과 조회수](BackendMaster/src/test/java/com/stepupbackend/service/BoardServiceTest.java), [댓글 삭제 권한](BackendMaster/src/test/java/com/stepupbackend/service/CommentServiceTest.java) |
| 웹 · MockMvc | 6 | [로그인 이동과 CSRF](BackendMaster/src/test/java/com/stepupbackend/security/SecurityWebMvcTest.java), 타인 글 수정·삭제 요청, 404 화면 |
| MySQL 통합 | 1 | [검색과 조회수 저장, 게시글 삭제 시 댓글 동시 삭제](BackendMaster/src/test/java/com/stepupbackend/repository/RepositoryIntegrationTest.java) |

**브라우저 검증**　자동 테스트 17개와 별도로 Playwright로 회원가입과 로그인, 게시글·댓글 작성과 삭제를 확인했습니다. 두 계정으로 같은 글을 열어 조회수와 버튼 표시도 비교했습니다.

[검증한 소스 d5e79b7](https://github.com/WJLee0417/servlet-to-spring-boot/commit/d5e79b746f35407d9f12b029f5abc1f74acf8b16) · [테스트 가이드](docs/testing.md)

## 로컬 실행

JDK 17, Maven 3.9 이상, Docker를 준비합니다. 저장소 루트에서 같은 PowerShell 창을 사용합니다.

<details>
<summary><b>MySQL 준비와 실행 명령</b></summary>

아래 명령은 재현용 MySQL을 로컬 3311번 포트에서 시작합니다. 임시 DB는 컨테이너를 종료하면 삭제됩니다. 기존 DB와 분리된 환경에서 사용하세요.

~~~powershell
$env:MYSQL_DATABASE = 'backend_master'
$env:MYSQL_USER = 'app_user'
$env:MYSQL_PASSWORD = [guid]::NewGuid().ToString('N')
$env:MYSQL_ROOT_PASSWORD = [guid]::NewGuid().ToString('N')
docker run -d --rm --name step-up-readme-db -p 127.0.0.1:3311:3306 `
  -e MYSQL_DATABASE -e MYSQL_USER -e MYSQL_PASSWORD -e MYSQL_ROOT_PASSWORD mysql:8.4.4
docker logs step-up-readme-db
~~~

컨테이너 로그에서 MySQL이 3306번 포트로 연결을 받을 준비가 됐는지 확인합니다. PC에서는 3311번 포트로 접속합니다. [.env.example](.env.example)은 변수 형식을 보여주는 파일이며 애플리케이션은 환경 변수를 직접 읽습니다.

~~~powershell
$env:DB_URL = 'jdbc:mysql://127.0.0.1:3311/backend_master?serverTimezone=Asia/Seoul&allowPublicKeyRetrieval=true&useSSL=false'
$env:DB_USERNAME = $env:MYSQL_USER
$env:DB_PASSWORD = $env:MYSQL_PASSWORD
Set-Location BackendMaster
mvn test
mvn spring-boot:run
~~~

[회원가입](http://localhost:8080/join) 후 [게시판](http://localhost:8080/boards)으로 이동합니다. 데모용 일반글과 댓글은 화면 캡처를 위해 따로 등록했습니다. 사용 후 Ctrl+C로 앱을 끝내고 `docker stop step-up-readme-db`로 임시 DB를 종료합니다.

</details>

DB 환경 변수가 없으면 MySQL 통합 테스트를 건너뜁니다. [테스트 환경 설정](docs/testing.md) · [문제 해결](docs/troubleshooting.md)
