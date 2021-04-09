2021-04-07 기준 서버 위치
: https://team10-mockup.herokuapp.com/

# API 리스트
## 투두리스트(board) 관련
| 번호 | 기능 | 메서드 | url | 설명/리턴|사용가능? |
|:---:|:---:|:---:|:---:|:---:|:---:|
|1| 전체목록 조회|GET|/board/lists|JSON|O|
|2| todo 목록 조회|GET|/board/todo|JSON|O|
|3| progress 목록 조회|GET|/board/progress|JSON|O|
|4| done 목록 조회|GET|/board/done|JSON|O|
|5| 카드 생성하기 | POST |/board/lists|JSON|O|
|6| 카드 내용보기 |GET|/board/{id}|JSON|O|
|7| 카드 수정하기 |POST|/board/lists/{id}| JSON  |X|
|8| 카드 삭제하기 |DELETE|/board/lists/{id}| JSON |O|
|9| 포스트 완료한 일로 이동|POST|/board/done/{id}| JSON |O|
|10| 포스트 이동|POST|/board/{id}?move=@| 성공/실패 |X|
||||
- 목록 조회 관련 예시
  - https://team10-mockup.herokuapp.com/board/lists
    - : 전체목록 가져와
  - https://team10-mockup.herokuapp.com/board/todo
    - : todo 탭의 목록을 가져와
  - https://team10-mockup.herokuapp.com/board/progress
    - : progress 탭의 목록을 가져와

- 포스트 이동에서 @기호는 >>  @=(todo/prog/done) 를 적어주면 됩니다 (아래 예시)
  - https://team10-mockup.herokuapp.com/board/1?move=todo
    - : id가 1번인 카드를 todo 탭으로 옮겨 줘
  - https://team10-mockup.herokuapp.com/board/7?move=done
    - : id가 7번인 카드를 done 탭으로 옮겨 줘
