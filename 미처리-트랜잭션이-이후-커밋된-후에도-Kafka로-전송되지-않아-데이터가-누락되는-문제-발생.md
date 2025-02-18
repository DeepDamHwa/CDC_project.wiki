# [문제 상황]
트랜잭션이 Active(진행중) 상태일 때는 아직 COMMIT/ROLLBACK이 발생하지 않았으므로 Kafka로 전송되지 않음.
하지만 이후 해당 트랜잭션이 COMMIT 되었음에도 불구하고 Kafka로 전송되지 않아 데이터가 누락되는 문제가 발생함.
<br>

# [문제 세부 설명]

1) 동시에 진행되는 트랜잭션 데이터 중, 마지막 반영된 데이터 기준 Offset 이 설정

![image](https://github.com/user-attachments/assets/7e34fe7b-17ed-4eb2-ab21-3db3de811e64)

2) 이후에 반영되는 COMMIT 데이터가 있더라도, OFFSET 설정으로 인해 REDO LOG 상에서 인지하지 못하여 누락데이터 발생
![image](https://github.com/user-attachments/assets/e52ae5f7-c861-428c-b2f5-6a8f7c2f4c99)


# [문제 분석] 
### 트랜잭션 상태 변경을 추적하지 못함
- 배치 실행 시 Active 상태의 트랜잭션은 Kafka로 전송하지 않도록 설계됨.
- 하지만 해당 트랜잭션이 이후 COMMIT 되었을 때, **마지막 작업 기준으로 설정된 Offset으로 인해 데이터가 처리되지 않고 그대로 누락**됨.
<br>

# [해결 방안] 

### ✅ **미처리 된 트랜잭션 데이터 정보를 추가로 관리**하며, COMMIT/ROLLBACK 여부를 추적 및 반영하여 데이터 정합성 유지.   
- COMMIT 이벤트가 발생한 미반영 데이터는 누락 데이터 없이 Kafka로 전송  
- ROLLBACK 이벤트가 발생한 미반영 데이터는 누락시켜 Kafka로 전송 방지  

<br><br>

### [해결 프로세스]

**1. ACTIVE_TRANS 테이블을 활용한 미처리 트랜잭션 저장**
- Active 상태의 트랜잭션 조회
```sql
SELECT XID, RS_ID, OPERATION, SEG_OWNER, TABLE_NAME, SQL_REDO, XIDUSN, XIDSLT
FROM V$LOGMNR_CONTENTS 
WHERE TABLE_NAME IN ('USERS', 'COMMENTS', 'EMOJI', 'INTERACTION', 'POST', 'ROLE')
AND XID IN (SELECT XID FROM V$TRANSACTION WHERE STATUS = 'ACTIVE');
```
![Image](https://github.com/user-attachments/assets/6ebdd237-6c15-4697-a990-d8eebab1d50a)
<br>
- Active 상태의 트랜잭션 정보 저장
```sql
INSERT INTO ACTIVE_TRANS (IDX, XID, REDO_VER, STATUS)
VALUES (NULL, ?, ?, NULL);
```
![Image](https://github.com/user-attachments/assets/a91b0a5a-49eb-4b57-847a-e5af67d030e0)
- 트랜잭션이 Active 상태이면 Kafka로 전송하지 않고, ACTIVE_TRANS 테이블에 저장하여 추적 가능하도록 개선
- STATUS 값을 NULL로 설정하여 아직 처리되지 않은 트랜잭션을 표시

<br> **2. 배치 실행 시 최우선으로 ACTIVE_TRANS 테이블에서 미처리 트랜잭션 조회 및 재확인**
```sql
SELECT IDX, XID, STATUS, REDO_VER
FROM ACTIVE_TRANS
WHERE STATUS IS NULL
ORDER BY IDX;
```
![Image](https://github.com/user-attachments/assets/18d4a99a-cf7a-44b7-b712-4651d216c3c8)
- 이전 배치에서 Active 상태였던 트랜잭션을 다시 조회하여 처리 여부를 확인하도록 로직 개선
- STATUS가 NULL이면 아직 처리되지 않은 트랜잭션이므로 추가 확인

<br> **3. `V$TRANSACTION`을 활용하여 현재 Active 상태인지 확인**
```sql
SELECT XID FROM V$TRANSACTION WHERE STATUS = 'ACTIVE';
```
![Image](https://github.com/user-attachments/assets/42e954ca-4803-474a-8ac1-aa53defb36dc)
- V$TRANSACTION에서 조회된 XID와 ACTIVE_TRANS 테이블의 데이터를 비교하여 여전히 Active 상태이면 다시 보류
- Active 상태가 아니면 4, 5번 진행

<br> **4. `V$LOGMNR_CONTENTS`를 활용한 'COMMIT' 또는 'ROLLBACK' 여부 확인**
```sql
SELECT OPERATION
FROM V$LOGMNR_CONTENTS
WHERE XID = ?
AND OPERATION IN ('ROLLBACK', 'COMMIT')
ORDER BY RS_ID DESC;
```
![Image](https://github.com/user-attachments/assets/d7b17872-f8d3-4c6a-95ea-ee6db836dbf4)
- OPERATION 값이 COMMIT이면, **Kafka로 전송하고** ACTIVE_TRANS 상태를 **COMMIT으로 업데이트**. 
- OPERATION 값이 ROLLBACK이면, **Kafka로 전송하지 않고** ACTIVE_TRANS 상태를 **ROLLBACK으로 업데이트**.

<br> **5. COMMIT된 트랜잭션을 Kafka로 전송한 후 ACTIVE_TRANS 상태 업데이트**
```sql
UPDATE ACTIVE_TRANS SET STATUS = 'COMMIT' WHERE XID = ?;
```
![Image](https://github.com/user-attachments/assets/09f230e4-88c2-4111-b214-5bf1d2757414)
- Kafka로 정상적으로 전송된 트랜잭션은 STATUS = 'COMMIT'으로 업데이트하여 중복 전송 방지
- ROLLBACK된 트랜잭션은 STATUS = 'ROLLBACK'으로 설정하여 불필요한 전송 방지

# [평가]
- Active 상태의 트랜잭션의 정보를 지속적으로 추적할 수 있었다.
- COMMIT이 완료된 트랜잭션 데이터를 조회하고 Kafka에 전송하여 데이터 정합성을 유지할 수 있었다.
- ROLLBACK된 트랜잭션 데이터는 Kafka 전송을 방지할 수 있었다.

<br><br>
