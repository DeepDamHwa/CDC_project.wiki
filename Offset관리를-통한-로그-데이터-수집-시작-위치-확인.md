### Redo Log 

DDL 또는 DML 문장에 의해 데이터베이스에 저장된 값 또는 테이더베이스 구조에 변경사항이 생기는 경우 이러한 정보를 놓치지 않고 저장하는 메모리 영역이다.  
해당 영역에 저장되는 정보들은 커밋되는 순간 LGWR(Log Writer)에 의해 Redo 로그 파일(Redo Log file)로 저장된다. 
다시 말해 메모리 영역에 저장된 데이터를 디스크에 쓴다고 보면 된다.

이때 보통 3개의 Redo 로그 파일이 운용되는데, REDO01_LOG -> REDO02.LOG -> REDO03.LOG 로 존재하게 된다.  
Redo 로그에 내용이 써지는 순서는 각 로그파일의 데이터량이 다 찰 경우, 01 -> 02 -> 03 -> 01 순서로 덮어쓰며 진행된다.

이때, 현재 가용되고 있는 Redo 파일 정보를 로그마이너 에게 알려주기 위해 다음과 같은 쿼리가 활용된다.  
  
![image](https://github.com/user-attachments/assets/ce95323e-50a6-482f-8df4-141615d233bd)

로그 마이너는 해당 로그 파일의 정보를 읽어, 트랜잭션 로그들을 처리하고 Kafka로 전송하는 일련의 과정이 가능해졌다.  
하지만 운용 과정 중, 다음과 같은 문제 상황을 마주할 수 있었다. 

![image](https://github.com/user-attachments/assets/6cbf4115-b0fe-4751-be63-8c4da6c8b21e)

로그 마이너는 "본인에게 펼쳐진 로그파일 기준"의 데이터만 확인 하기 때문에, 로그 파일 데이터가 가득차서 넘어가는 시점에서 일부 데이터가 누락되는 문제가 발견되었다.

이에 따라, 다음과 같은 해결책을 구사하였다.

1. 현재 운용되고 있는 로그파일의 번호와, 이전 Batch 작업에서 운용된 로그파일의 번호를 추출한다.  
  
![image](https://github.com/user-attachments/assets/3b367414-5f33-48ce-9a52-553478de754d)

2. 이전 배치 작업의 로그 파일 번호가 같을 경우 기존의 로직을 수행한다.  
  
![image](https://github.com/user-attachments/assets/6d8ba78a-1daa-4662-8612-1e903628f606)

3. 이전 배치 작업과 같지 않다면, 이전 배치 작업에서 열었던 로그 파일에서부터 현재 펼쳐진 로그 파일까지 모두 살피며 로직을 수행한다.  
  
![image](https://github.com/user-attachments/assets/dac0be98-01f0-4392-a87a-292389138f9a)

이때, 01, 02, 03 의 로그파일이 존재할 때, 01 -> 02 -> 03 -> 01 -> 02 순으로 진행되는 점을 추가 고려하였다.  

해당 과정을 통해 이전 배치 작업에서 활용된 로그파일과 현재 운용되는 로그 파일 사이에서 발생된 누락 데이터를 모두 Capture 할 수 있게 되었다.

<br><br><br><br><br>
+ 현재 시현 DB 꺼져있어서, 테이블 정보도 같이 보여주면 좋을 듯?  
쿼리문도  
[DB SAVE_WORK 테이블 캡쳐]

![image](https://github.com/user-attachments/assets/1a671fe8-480c-4e35-a51d-fb939c31e53b)
