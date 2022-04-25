# [TicketBox](https://github.com/HJK9810/Java_ticketing/tree/main/code/TicketBox) : 티켓팅 프로그램  
> 1. 이용권 종류, 시간, 주민번호 앞자리, 티켓수, 우대사항등을 입력 => 가격 출력
> 2. 계속하지 않을경우, 입력한 티켓들 출력
> 3. 최종 종료 직전, 숫자 0을 입력할 경우 데이터 분석 결과로 이동, 분석내용 출력

### 목차
* [class 구성](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#class-%EA%B5%AC%EC%84%B1)
    * [class별 설명](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox/_edit#class%EB%B3%84-%EC%84%A4%EB%AA%85)
* [출력결과](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#%EC%B6%9C%EB%A0%A5-%EA%B2%B0%EA%B3%BC)
    * [티켓팅 실행](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#%ED%8B%B0%EC%BC%93%ED%8C%85-%EC%8B%A4%ED%96%89)
    * [분석 출력결과](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#%EB%B6%84%EC%84%9D-%EC%B6%9C%EB%A0%A5%EA%B2%B0%EA%B3%BC)
    * [티켓반복실행](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#%ED%8B%B0%EC%BC%93-%EB%B0%98%EB%B3%B5-%EC%84%A0%ED%83%9D%EC%8B%9C)
* [분석저장된 파일](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#%EB%B6%84%EC%84%9D-%EC%A0%80%EC%9E%A5%EB%90%9C-%ED%8C%8C%EC%9D%BC--ticketing)

### class 구성
```
├── TickeBox
│    ├── Ticketing.java
│    ├── SystemFunc.java
│    ├── InputData.java
│    ├── ReadFile.java
│    ├── CalTickets.java
│    ├── CheckTickets.java
│    ├── SaveVals.java
│    ├── PrintUI.java
│    ├── StaticValue.java
│    └── OrderData.java
```

#### class별 설명
* Ticketing.java : main  
* SystemFunc.java : 메인으로 돌아가는(반복문 포함) 시스템   

* InputData.java : 데이터 입력 - scanner 사용  
* PrintUI.java : console에 데이터 출력  
* CalTickets.java : 모든 계산부분  
* CheckTickets.java : 파일을 읽은 결과 분석   

* SaveVals.java : 데이터 저장 & 파일에 데이터 입력  
* ReadFile.java : 파일 읽기   

* StaticValue.java : 모든 상수 저장 클래스  
* OrderData.java : 각 데이터(객체화) 저장클래스 

### 출력 결과  
#### 티켓팅 실행   
![image](https://user-images.githubusercontent.com/50227588/164381334-a8535083-1544-464a-9d1e-67a3e5bc702c.png)   
#### 분석 출력결과   
![image](https://user-images.githubusercontent.com/50227588/164374635-13366c72-7cf0-4e3f-b8bc-c25ca6356a42.png)   
![image](https://user-images.githubusercontent.com/50227588/164374682-fe8f44b1-32db-4049-9b20-4044b308298b.png)

#### 티켓 반복 선택시?  
![image](https://user-images.githubusercontent.com/50227588/164374547-2c777640-8e50-4683-bd30-954df76986ce.png)   


### 분석 저장된 파일 : [ticketing](https://github.com/HJK9810/Java_ticketing/tree/main/ticketing)  
