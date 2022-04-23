> [C_ticketing](https://github.com/HJK9810/C_ticketing)  
> 해당 C 프로그램을 java로 바꾸기
<br>
<br>

### code
> #### LotteTicketBox
> #### DataAnalysis
> #### [Ticketbox](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#ticketbox--%ED%8B%B0%EC%BC%93%ED%8C%85-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8)
<br><br><br>

### class 구성
#### LotteTicketBox : 티켓팅 프로그램
* Ticketing.java : main  
* TicketSys.java : 메인으로 돌아가는(반복문 포함) 시스템  
 
* InputData.java : 데이터 입력 - scanner 사용  
* PrintUI.java : console에 데이터 출력  
* CalTickets.java : 모든 계산부분  
* SaveVals.java : 데이터 저장 & 파일에 데이터 입력  
 
* StaticValue.java : 모든 상수 저장 클래스  
* OrderData.java : 각 데이터(객체화) 저장클래스  

#### DataAnalysis : 티켓팅 데이터 분석 
* Analysis.java : main   

* ReadFile.java : csv 파일 읽기  
* PrintFile.java : csv 파일 쓰기 
* PrintList.java : 출력  
* CheckTickets.java : 파일 분석   

* StaticValue.java : 모든 상수 저장 클래스  

#### [Ticketbox](https://github.com/HJK9810/Java_ticketing/wiki/TicketBox#ticketbox--%ED%8B%B0%EC%BC%93%ED%8C%85-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8) : 티켓팅 프로그램 - 데이터분석 포함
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
