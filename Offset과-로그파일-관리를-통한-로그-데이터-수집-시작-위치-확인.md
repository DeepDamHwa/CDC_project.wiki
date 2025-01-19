# [문제 상황]
로그 파일 데이터가 가득차서 다음 로그 파일로 넘어가는 시점에서 일부 데이터가 누락되는 문제가 발견  
이는 데이터 Source DB -> Target DB 동기화 과정에 있어서 큰 문제로 야기 될 수 있음

# [문제 분석]
### Redo 로그

Oracle에서 데이터베이스에 저장된 값 또는 데이터베이스 구조에 변경사항이 생기는 경우 이러한 정보를 놓치지 않고 저장하는 메모리 영역이다.  
따라서, 데이터의 변경(DDL, DML, TCL등)이 발생했다면 모두 Rodo 로그 파일에 기록되게 된다.  

OracleDB에서는 보통 3개의 Redo 로그 파일이 운용되는데, REDO01_LOG, REDO02.LOG, REDO03.LOG 로 존재하게 된다.  
이때, 현재 가용되고 있는 Redo 파일 정보를 로그마이너 에게 알려주기 위해 다음과 같은 쿼리가 활용된다.  
  
![image](https://github.com/user-attachments/assets/ce95323e-50a6-482f-8df4-141615d233bd)

로그 마이너는 해당 로그 파일의 정보를 읽어, 트랜잭션 로그들을 처리하기 때문에 해당 로그파일 정보로 DML 추출이 가능해졌다.

<br>
하지만 운용 과정 중, 다음과 같은 문제 상황을 마주할 수 있었다. 

![image](https://github.com/user-attachments/assets/6cbf4115-b0fe-4751-be63-8c4da6c8b21e)

**로그 마이너는 "본인에게 펼쳐진 로그파일 기준"의 데이터만 확인 하기 때문에, 로그 파일 데이터가 가득차서 넘어가는 시점에서 일부 데이터가 누락되는 문제가 발견되었다.**

<br>

# [해결 방안]

이에 따라, 다음과 같은 해결책을 구사하였다.

1. 현재 운용되고 있는 로그파일의 번호와, 이전 Batch 작업에서 운용된 로그파일의 번호를 추출한다.  

**1-1) 현재 운용되고 있는 로그파일 조회 (CURRENT)**

![image](https://github.com/user-attachments/assets/217cc874-970e-4e15-a914-8fac9ade964e)

**1-2) 이전 Batch 작업에서 운용되었던 로그파일 번호 조회 (SAVE_LAST_WORK Table)**

![image](https://github.com/user-attachments/assets/718bdbc9-d981-4339-9a23-a3cc9be4ea63)


2. 이전 배치 작업의 로그 파일 번호가 같을 경우 기존의 로직을 수행한다.  
  
![image](https://github.com/user-attachments/assets/6d8ba78a-1daa-4662-8612-1e903628f606)

3. 이전 배치 작업과 같지 않다면, 이전 배치 작업에서 열었던 로그 파일에서부터 현재 펼쳐진 로그 파일까지 모두 살피며 로직을 수행한다.  
  
![image](https://github.com/user-attachments/assets/dac0be98-01f0-4392-a87a-292389138f9a)

이때, 01, 02, 03 의 로그파일이 존재할 때, 01 -> 02 -> 03 -> 01 -> 02 순으로 진행되는 점을 추가 고려하였다.  

해당 과정을 통해 이전 배치 작업에서 활용된 로그파일과 현재 운용되는 로그 파일 사이에서 발생된 누락 데이터를 모두 캡처 할 수 있게 되었다.

# [평가]
- 누락데이터 없이 이전 로그 파일부터 현 시점의 로그 파일까지의 데이터 모두 조회 및 전송하도록 개선
![image](https://github.com/user-attachments/assets/ab3cbd2d-14dc-47c6-bd26-34654601b604)


<br><br><br><br><br>

+ 너무 코드를 보여주는 것 같아서, 어떻게 작성 할 수 있을 지 고민 중 ㅜ 말로 쓰자니 너무 어려움  

