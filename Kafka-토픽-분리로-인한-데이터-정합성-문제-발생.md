# [문제 상황]
Data Loader에서 토픽 처리 과정에서, 테이블별로 발행된 Kafka 토픽이 병렬 처리되면서 DML 순서 불일치로 데이터 정합성 문제가 발생함.

# [문제 분석]
### 테이블별로 각각 발행된 Kafka토픽
<img width="70%" alt="스크린샷 2025-02-15 오전 3 01 27" src="https://github.com/user-attachments/assets/793221ed-15b1-4823-996d-7a3fb2414cf8" />
<br><br>
초기 시스템 구조는, ⬆️위의 코드와 같이 테이블별로 Kafka 토픽을 발행하는 방식이였다. 하지만 Data Loader가 토픽을 읽어 처리하는 과정에서 다음과 같은 에러⬇️를 마주했다.
<br><br>

```
(생략)
이벤트 수신...
Post
INSERT
302
이벤트 수신...
Interation
INSERT
1222
이벤트 수신...
Post
INSERT
303
이벤트 수신...
User
INSERT
98
예외 발생
이벤트 수신...
Post
INSERT
304
org.springframework.orm.jpa.JpaObjectRetrievalFailureException: Unable to find com.example.cdcconsumer.domain.user.User with id 109
	at org.springframework.orm.jpa.EntityManagerFactoryUtils.convertJpaAccessExceptionIfPossible(EntityManagerFactoryUtils.java:376)
(생략)
이벤트 수신...
Interation
INSERT
1223
이벤트 수신...
Post
INSERT
305
이벤트 수신...
User
INSERT
99
(생략)
```
<br>
해당 에러를 보면, id가 109인 Users가 insert 되기도 전에 참조하는 Post를 insert하려고 시도하면서 발생한 문제였다.<br>
원인은 각 토픽들이 병렬적으로 처리되어 순서가 보장되어야 하는 DML 로그들이 순서 상관없이 처리되면서, 데이터 정합성 문제가 발생한 것이였다.<br><br><br>

<img width="50%" alt="스크린샷 2025-02-15 오전 3 01 27" src="https://github.com/user-attachments/assets/adbd447e-703f-4f71-b049-bd5d9eb2489e" />

<br><br>

# [해결 방안]

1. 모든 테이블의 DML 로그를 하나의 토픽으로 발행한다.
&nbsp;&nbsp;&nbsp;➡ 테이블별로 상이한 컬럼 정보를 포함할 수 있는 메시지 구조 필요

2. 테이블의 컬럼 정보를 문자열 형태로 직렬화하여 발행
  

3. 구독 측에서 문자열을 파싱하여 각 테이블에 맞는 형식으로 변환 후 MySQL에 동기화

# [평가]
- 해당 과정을 통해 DML의 순서를 보장하여 데이터 정합성을 유지함.
<img width="50%" alt="스크린샷 2025-02-15 오전 3 01 27" src="https://github.com/user-attachments/assets/2df40acb-a8b9-4fb6-937a-b8ac85bdc801" />


<br><br><br><br><br>

