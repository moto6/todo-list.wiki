# API 리스트

### Board 관련

| 번호 | 기능 | 메서드 | url | 설명/리턴|완료 |
|:---:|:---:|:---:|:---:|:---:|:---:|
|1| 전체목록 조회|GET|/board/lists|JSON|O|
|2| todo 목록 조회|GET|/board/todo|JSON|O|
|3| progress 목록 조회|GET|/board/progress|JSON|O|
|4| done 목록 조회|GET|/board/done|JSON|O|
|5| 카드 생성하기 | POST |/board/lists| TRUE/FALSE |O|
|6| 카드 내용보기 |GET|/board/{id}|JSON|O|
|7| 카드 수정하기 |PUT|/board/lists/{id}| JSON  |O|
|8| 카드 삭제하기 |DELETE|/board/lists/{id}| TRUE/FALSE |O|

### API 사용 도움말 
- 7번 항목 카드 수정하기 POST >> PUT 메서드로 변경
  - 예시) 보낼때 넣어 줄 JSON 데이터 샘플
  ```
  {
    "title" : "밤이되면티비가내유일한친구",
    "contents" : "아침해가떠오르고서야잠이들죠",
    "category" : "DONE"
  }
  ```
  ```
  {
    "title" : "밤이되면티비가내유일한친구",
    "contents" : "저녁해아침해가떠오르고서야잠이들죠",
    "category" : "TODO"
  }
  ```

> 기타 ) 불필요한 기존 메서드(쿼리스트링 사용, done으로 이동 전용) 삭제
<br>

### Board API 사용 예시
- https://{서버}/board/lists
  - : 전체목록 가져와
- https://{서버}/board/todo
  - : todo 탭의 목록을 가져와
- https://{서버}/board/progress
  - : progress 탭의 목록을 가져와

<br> <br>

------------------------------
<br> <br> 

### Log 관련
| 기능 | 메서드 | url | 설명|
|:---:|:---:|:---:|:---:|
|로그 리스트 받아오기|GET|/log/lists|O|
|로그 리스트 중 N개 받아오기|GET|/log/lists/{#}|O|

> 요청갯수22 >> 보유데이터가 5개(적은경우) : 5개만 보내기
<br>

### Log API 사용 예시
- https://{서버}/log/lists
  - 로그 리스트 전체 받아오기
- https://{서버}/log/lists/22
  - 로그 리스트 중 22개만 받아오기

<br> <br>

------------------------------
<br> <br> 

# 미뤄둠 : 우선순위 변경
| 기능 | 메서드 | url | 완료|
|:---:|:---:|:---:|:---:|
| 포스트 우선순위 변경|POST|/board/{id}?order=#|X|
| 포스트 이동+우선순위 변경|POST|/board/{id}?order=#?move=#|X|
||||

