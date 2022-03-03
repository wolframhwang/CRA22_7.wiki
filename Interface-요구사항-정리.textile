1. 사용자로부터 입력을 받는다.
2. 명령어 ADD, DEL, SCH, MOD로 구분한다.
2-1. 그 외 명령어가 들어올 때 예외처리 추가
2-2. 명령어별 Parameter 개수가 적절한지 확인
2-3. Parameter 별 정합성 검사
3. DB로 Requst를 보낸다.
3-1. DB로 보내는 Request 정의 필요
4. 결과에 맞게 출력한다.