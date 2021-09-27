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



- **전체 조회**

  - `GET /community/{categoriId}`
  - Request
    * Header `사용자 정보`

  * Response

    - OK 200

    - List<PostResponseDto>

      ```
      {
      	"posts": [
      		{
      			"id": "postID",
                  "userId": "작성자ID",
                  "categoryId": "카테고리ID",
                  "title": "제목",
      			"contents": "내용",
      			"image": "사진",
      			"viewCount": "조회수"
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		},
      		{
      			"id": "postID",
                  "userId": "작성자ID",
                  "categoryId": "카테고리ID",
                  "title": "제목",
      			"contents": "내용",
      			"image": "사진",
      			"viewCount": "조회수"
      			"createdDate": "등록일",
      			"lastModifiedDate": "수정일"
      		}
      	]
      }
      ```

  * 타입

    | 속성             | 타입                         |
    | ---------------- | ---------------------------- |
    | id               | Long                         |
    | userId           | Long                         |
    | categoryId       | Long                         |
    | title            | String                       |
    | contents         | String                       |
    | image            | String                       |
    | viewCount        | Long                         |
    | createdDate      | String "yyyy-MM-dd hh:mm:ss" |
    | lastModifiedDate | String "yyyy-MM-dd hh:mm:ss" |

    



# 코인

# 뉴스