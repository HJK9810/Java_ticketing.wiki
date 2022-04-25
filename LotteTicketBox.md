# [LotteTicketBox](https://github.com/HJK9810/Java_ticketing/tree/main/code/LotteTicketBox) : 티켓팅 프로그램  
> 1. 이용권 종류, 시간, 주민번호 앞자리, 티켓수, 우대사항등을 입력 => 가격 출력
> 2. 계속하지 않을경우, 입력한 티켓들 출력

### 목차
* [class 구성](https://github.com/HJK9810/Java_ticketing/wiki/LotteTicketBox#class-%EA%B5%AC%EC%84%B1)
    * [class별 설명](https://github.com/HJK9810/Java_ticketing/wiki/LotteTicketBox#class%EB%B3%84-%EC%84%A4%EB%AA%85)

### class 구성
```
├── TickeBox
│    ├── Ticketing.java
│    ├── TicketSys.java
│    ├── InputData.java
│    ├── CalTickets.java
│    ├── SaveVals.java
│    ├── PrintUI.java
│    ├── StaticValue.java
│    └── OrderData.java
```

#### class별 설명
* Ticketing.java : main  
* TicketSys.java : 메인으로 돌아가는(반복문 포함) 시스템  
 
* InputData.java : 데이터 입력 - scanner 사용  
* PrintUI.java : console에 데이터 출력  
* CalTickets.java : 모든 계산부분  
* SaveVals.java : 데이터 저장 & 파일에 데이터 입력  
 
* StaticValue.java : 모든 상수 저장 클래스  
* OrderData.java : 각 데이터(객체화) 저장클래스  