# JDBC 이해

키워드
- JDBC
## 복습내용
**JDBC 기술이 나온 이유**
애플리케이션을 개발할 때 중요한 데이터는 대부분 데이터베이스에 보관한다.

**클라이언트, 애플리케이션, 데이터베이스**
<img width="785" height="248" alt="스크린샷 2026-12-01 오후 4 06 26" src="https://github.com/user-attachments/assets/c64d9c9e-987e-48fb-b80e-1a402c789014" />

클라이언트가 애플리케이션 서버를 통해 데이터를 저장하거나 조회를 하면, 애플리케이션 서버는 다음과 같은 데이터배이스를 사용한다.

**애플리케이션과 데이터베이스 - 일반적인 사용법**
<img width="781" height="255" alt="스크린샷 2026-12-01 오후 4 08 21" src="https://github.com/user-attachments/assets/3748f12e-68ed-47fe-b133-2dc1af4a2262" />

- 커넥션 연결 : TCP/IP를 사용해 커넥션을 연결한다.
- SQL 전달: 애플리케이션 서버는 DB가 이해할 수 있는 SQL을 연결된 커넥션을 통해 DB에 전달한다.
- 결과 응답: DB에 전달된 SQL을 수행하고 그 결과를 애플리케이션 서버에 응답한다. 애플리케이션 서버는 응답 결과를 활용해 클라이언트에게 제공한다.

**애플리케이션 서버와 데이터베이스 - 데이터베이스의 변경**
<img width="769" height="286" alt="스크린샷 2026-12-01 오후 4 10 49" src="https://github.com/user-attachments/assets/38e64ece-f648-4c47-b515-3f004154ea1f" />

문제가 있다. 각각의 데이터베이스마다 커넥션을 연결하는 방법, SQL을 전달하는 방법, 결과를 응답하는 방법이 다르다. 

2가지 문제
- DB를 다른 종류의 DB로 변경한다면 애플리케이션 서버에 개발된 DB코드도 함께 변경해야한다. 
- 개발자가 각각의 DB마다 커넥션 연결, SQL전달, 결과의 응답을 받는 방법을 알아야한다. 

이러한 문제를 해결하기 위해 등장한게 JDBC라는 자바 표준이다. 

**JDBC 표준 인터페이스**
JDBC(Java Database Connectivity)는 자바에서 데이터베이스에 접속할 수 있도록 하는 자바 API이다.
JDBC는 DB에서 자료를 쿼리하거나 업데이트하는 방법을 제공한다. 

<img width="790" height="370" alt="스크린샷 2026-12-01 오후 4 15 41" src="https://github.com/user-attachments/assets/7f27c051-72fd-4c79-899e-fd438efe37b9" />

애플리케이션 로직은 DB에 직접 접근하지 않고 JDBC 표준 인터페이스를 통해서만 DB와 통신한다.

**JDBC 표준 인터페이스는 3가지 역할을 정의**
- java.sql.Connection - 연결
- java.sql.Statement - SQL을 담은 내용
- java.sql.ResultSet - SQL 요청 응답

개발자는 JDBC 표준 인터페이스만 사용해서 개발을하면 된다. 물론 인터페이스 규격일 뿐이라 실제 동작은 하지 않는다.

Java는 표준 인터페이스만 정의하고, 각 DB벤더(회사)가 그 인터페이스를 자기 DB에 맞게 구현해서 드라이버 라이브러리로 제공한다. 이것을 JDBC드라이버라고 한다.

- MySQL DB에 접근하는 것은 MySQL JDBC 드라이버
- Oracle DB에 접근하는 건 Oracle JDBC 드라이버

 개발자는 표준 인터페이스로 코드를 작성하고 사용할 DB의 드라이버만 프로젝트에 추가하면 된다.

 **MySQL 드라이버 사용**
<img width="771" height="349" alt="스크린샷 2026-12-01 오후 4 36 43" src="https://github.com/user-attachments/assets/a1df07d6-e4a3-44e8-b8ee-a6074d63b3a1" />

**Oracle 드라이버 사용**
<img width="782" height="320" alt="스크린샷 2026-12-01 오후 4 36 58" src="https://github.com/user-attachments/assets/fe33f33f-de24-429e-9b29-242e7602c1e7" />

**JDBC를 이용해서 문제를 해결**
- DB를 다른 종류의 DB로 변경하면 애플리케이션 서버의 DB사용 코드도 함께 변경해야 하는 문제를 해결
  - 애플리케이션 로직은 JDBC 표준 인터페이스만 의존하면 된다. DB를 다른 종류로 변경하고 싶으면 JDBC 구현 라이브러리만 변경하면 된다.
- 개발자가 각각 DB마다 커넥션 연결, SQL 전달, 결과를 응답 받는 방법을 새로 학습해야 하는 문제 해결
  - JDBC 표준 인터페이스만 학습하면 다른 DB에 모두 동일하게 적용할 수 있다. 

**표준화의 한계**
JDBC를 사용해서 문제를 해결했지만 각각의 DB마다 SQL, 데이터 타입 등 사용법이 다르다. DB를 변경하면 JDBC코드는 변경하지 않아도 되지만 SQL은 해당 DB에 맞게 변경해야한다. 

이러한 문제는 JPA를 사용해 각각의 DB마다 다른 SQL을 정의해야하는 문제를 해결할 수 있다. 
## 정리
* JDBC 사용 이전에는 DB마다 연결, SQL 실행, 결과 조회 방식이 달라 애플리케이션 로직이 특정 DB에 종속되었고, 개발자도 DB별 API를 각각 학습해야 했다.
* JDBC 표준 인터페이스로 연결, SQL 실행, 결과 조회 방식은 통일되었다.
* 다만 표준화에는 한계가 있다. SQL 문법과 DB 고유 기능은 여전히 DB마다 다르므로, DB를 교체하면 드라이버와 URL 외에 쿼리 부분도 수정이 필요할 수 있다.

# 출처
스프링 DB 1편 - 데이터 접근 핵심 원리
- https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-db-1/dashboard?cid=328723
