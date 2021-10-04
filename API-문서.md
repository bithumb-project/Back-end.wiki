# 사용자

> 회원가입/로그인/프로필 관리/비밀번호 찾기

- 헤더이름 : `BITHUMB-TECH`

```
사용자 토큰값
```

### 사용자
| 속성             | 의미       | 타입                         |
| ---------------- | ---------- | ---------------------------- |
| id               | 게시글ID   | Long                         |
| email            | 이메일     | String                       |
| nickname         | 별명       | String                       |
| profile          | 사진       | String                       |
| createdDate      | 등록일     | String "yyyy-MM-dd hh:mm:ss" |
| lastModifiedDate | 수정일     | String "yyyy-MM-dd hh:mm:ss" |

### 회원 가입
- `post`, `/api/v1/member`
- Request
  - `email`, `password`, `nickname` 
  - ```
    {
      "email": "test@test.com",
      "password": "test1232!",
      "nickname": "tester"
    }
    ```
  - 아래의 case에서는 요청이 전달되지 않습니다.
    - `email`이 비어있거나 이메일 형식이 아닌 경우
    - 'password`가 비어있거나 8~15자리의 영문/숫자/특수문자의 조합이 아닌 경우
    - 'nickname`이 비어있는 경우

- Response
  - `200`(Ok)
  - ```
    {
      "Sign-Up Successful!"
    }
    ```

### 로그인
-`post`, `/api/v1/login`
- Request
  - `email`, `password`
  - ```
    {
      "email": "test@test.com",
      "password": "test1232!",
    }
    ```
- Response
  - `200`(Ok)
  - ```
    {
      "jwt": "adsfasdfasdf" # 임의의 문자열
    }
    ```



# 커뮤니티

> 자유게시판/인증게시판/BEST게시판
>
> - 기본 형식 : /community/{categoryId}
> - categoryId : 자유 `0`, 인증 `1`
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


### 게시판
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
      			"viewCount": "조회수",
      			"recommend": "추천수",
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		}
      	]
      }
      ```

- **카테고리별 게시글 조회**

  - `GET /community/{categoryId}`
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
      			"viewCount": "조회수",
      			"recommend": "추천수",
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		}
      	]
      }
      ```
- **인기글 조회**

  - `GET /community/best`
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
              "nickname": "댓글작성자별명",
              "contents": "내용"
            },
            {
            	"id": "commentID",
              "postId": "게시글ID"
              "userId": "댓글작성자ID",
              "nickname": "댓글작성자별명",
              "contents": "내용"
            }
          ],
          "createdDate": "등록일",
          "lastModifiedDate": "수정일"
      }
      ```

    - 실패(작성자가 아님/권한 없음) 403

- **게시글 삭제**

  - `DELETE /community/post/{postId}`
  - Request
    * Header `사용자 정보`

  * Response
    - 성공 OK 200
    - 실패(작성자가 아님/권한 없음) 403

- **게시글 추천**

  - `POST /recommend/{postId}`

  - Request

    - Header `사용자 정보`

  - Response

    - 성공 OK 200

### 댓글

- **댓글 작성**

  - `POST /comments/{postId}`

  - Request

    * Header `사용자 정보`

    * Body

      ```
      {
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

  - `PUT /comments/{commentsId}`

  - Request

    * Header `사용자 정보`

    * Body

      ```
      {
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

    - 실패(작성자가 아님/권한 없음) 403

- **댓글 삭제**

  - `DELETE /comments/{commentsId}`
  - Request
    * Header `사용자 정보`
  - Response
    - 성공 OK 200
    - 실패(작성자가 아님/권한 없음) 403
   





# 코인

# 뉴스