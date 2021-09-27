# 사용자

> 회원가입/로그인/프로필 관리/비밀번호 찾기

- 헤더이름 : `BITHUMB-TECH`

```
사용자 토큰값
```


# 게시판

> 자유게시판/인증게시판/BEST게시판
>
> - 기본 형식 : /community/{categoriId}
> - categoriId : 자유 `1`, 인증 `2`, BEST `3`
> - 페이징 되어 한 페이지에 게시글 20개씩 보임

### 타입

> 게시판

| 속성             | 의미       | 타입                         |
| ---------------- | ---------- | ---------------------------- |
| id               | 게시글ID   | Long                         |
| userId           | 작성자ID   | Long                         |
| nickname         | 작성자별명 | String                       |
| categoryId       | 카테고리ID | Long                         |
| title            | 제목       | String                       |
| contents         | 내용       | String                       |
| image            | 사진       | String                       |
| viewCount        | 조회수     | Long                         |
| recommend        | 추천수     | Long                         |
| comments         | 댓글       | List<Comments>               |
| createdDate      | 등록일     | String "yyyy-MM-dd hh:mm:ss" |
| lastModifiedDate | 수정일     | String "yyyy-MM-dd hh:mm:ss" |

> 댓글

| 속성             | 의미         | 타입                         |
| ---------------- | ------------ | ---------------------------- |
| id               | 댓글ID       | Long                         |
| postId           | 게시글ID     | Long                         |
| userId           | 댓글작성자ID | Long                         |
| nickname         | 작성자별명   | String                       |
| contents         | 내용         | String                       |
| createdDate      | 등록일       | String "yyyy-MM-dd hh:mm:ss" |
| lastModifiedDate | 수정일       | String "yyyy-MM-dd hh:mm:ss" |



- **전체 게시글 조회**

  - `GET /community/`
  - Request
    * Header `사용자 정보`

  * Response

    - 성공 OK 200

    - Page<PostResponseDto>

      ```
      {
      	"posts": [
      		{
      			"id": "postID",
                  "userId": "작성자ID",
                  "nickname": "작성자별명",
                  "categoryId": "카테고리ID",
                  "title": "제목",
      			"contents": "내용",
      			"image": "사진",
      			"viewCount": "조회수",
      			"recommend": "추천수",
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		},
      		{
      			"id": "postID",
                  "userId": "작성자ID",
                  "nickname": "작성자별명",
                  "categoryId": "카테고리ID",
                  "title": "제목",
      			"contents": "내용",
      			"image": "사진",
      			"viewCount": "조회수",
      			"recommend": "추천수",
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		}
      	]
      }
      ```

- **카테고리별 게시글 조회**

  - `GET /community/{categoriId}`
  - Request
    * Header `사용자 정보`

  * Response

    - 성공 OK 200

    - Page<PostResponseDto>

      ```
      {
      	"posts": [
      		{
      			"id": "postID",
                  "userId": "작성자ID",
                  "nickname": "작성자별명",
                  "categoryId": "카테고리ID",
                  "title": "제목",
      			"contents": "내용",
      			"image": "사진",
      			"viewCount": "조회수",
      			"recommend": "추천수",
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		},
      		{
      			"id": "postID",
                  "userId": "작성자ID",
                  "nickname": "작성자별명",
                  "categoryId": "카테고리ID",
                  "title": "제목",
      			"contents": "내용",
      			"image": "사진",
      			"viewCount": "조회수",
      			"recommend": "추천수",
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		}
      	]
      }
      ```

- **게시글 상세 조회**

  - `GET /community/post/{postId}`

  - Request

    * Header `사용자 정보`

  - Response

    - 성공 OK 200

    - PostResponseDto

      ```
      {
          "id": "postID",
          "userId": "작성자ID",
          "nickname": "작성자별명",
          "categoryId": "카테고리ID",
          "title": "제목",
          "contents": "내용",
          "image": "사진",
          "viewCount": "조회수",
          "recommend": "추천수",
          "comments": [
            {
              "id": "댓글ID",
              "postId": "게시글ID"
              "userId": "댓글작성자ID",
              "nickname": "작성자",
              "contents": "내용",
              "createdDate": "등록일",
              "lastModifiedDate": "수정일"
            },
            {
            	"id": "댓글ID",
              "postId": "게시글ID"
              "userId": "댓글작성자ID",
              "nickname": "작성자",
              "contents": "내용",
              "createdDate": "등록일",
              "lastModifiedDate": "수정일"
            }
          ],
          "createdDate": "등록일",
          "lastModifiedDate": "수정일"
      }
      ```

- **게시글 작성**

  - `POST /community/post`

  - Request

    * Header `사용자 정보`

    * Body

      ```
      {
          "categoryId": "카테고리ID",
          "title": "제목",
          "contents": "내용",
          "image": "사진"
      }
      ```

  * Response

    - 성공 OK 200

    - PostResponseDto

      ```
      {
          "id": "postID",
          "userId": "작성자ID",
          "nickname": "작성자별명",
          "categoryId": "카테고리ID",
          "title": "제목",
          "contents": "내용",
          "image": "사진",
          "viewCount": "조회수",
          "recommend": "추천수",
          "createdDate": "등록일",
          "lastModifiedDate": "수정일"
      }
      ```

- **게시글 수정**

  - `PUT /community/post/{postId}`

  - Request

    * Header `사용자 정보`

    * Body

      ```
      {
          "categoryId": "카테고리ID",
          "title": "제목",
          "contents": "내용",
          "image": "사진"
      }
      ```

  * Response

    - 성공 OK 200

    - PostResponseDto

      ```
      {    
      	"id": "postID",
      	"userId": "작성자Id"
          "nickname": "작성자별명",
          "categoryId": "카테고리ID",
          "title": "제목",
          "contents": "내용",
          "image": "사진",
          "viewCount": "조회수",
          "recommend": "추천수",
          "comments": [
            {
              "id": "commentID",
              "postId": "게시글ID"
              "userId": "댓글작성자ID",
              "nickname": "작성자",
              "contents": "내용"
            },
            {
            	"id": "commentID",
              "postId": "게시글ID"
              "userId": "댓글작성자ID",
              "nickname": "작성자",
              "contents": "내용"
            }
          ],
          "createdDate": "등록일",
          "lastModifiedDate": "수정일"
      }
      ```

    - 실패(작성자가 아님/권한 없음) 401

- **게시글 삭제**

  - `DELETE /community/post/{postId}`
  - Request
    * Header `사용자 정보`

  * Response
    - 성공 OK 200
    - 실패(작성자가 아님/권한 없음) 401

- **댓글 작성**

  - `POST /comments/{postId}`

  - Request

    * Header `사용자 정보`

    * Body

      ```
      {
          "postId": "게시글ID",
          "title": "제목",
          "contents": "내용"
      }
      ```

  * Response

    - 성공 OK 200

    - CommnetsResponseDto

      ```
      {
          "id": "댓글ID",
          "postId": "게시글ID"
          "userId": "댓글작성자ID",
          "nickname": "작성자",
          "contents": "내용",
          "createdDate": "등록일",
          "lastModifiedDate": "수정일"
      }
      ```

- **댓글 수정**

  - `PUT /comments/{postId}`
  - Request
    * Header `사용자 정보`

  * Response

    - 성공 OK 200

    - CommnetsResponseDto

      ```
      {
          "id": "댓글ID",
          "postId": "게시글ID"
          "userId": "댓글작성자ID",
          "nickname": "작성자",
          "contents": "내용",
          "createdDate": "등록일",
          "lastModifiedDate": "수정일"
      }
      ```

    - 실패(작성자가 아님/권한 없음) 401

- **댓글 삭제**

  - `DELETE /comments/{postId}`
  - Request
    * Header `사용자 정보`
  - Response
    - 성공 OK 200
    - 실패(작성자가 아님/권한 없음) 401



# 코인

# 뉴스