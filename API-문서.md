# 사용자
> 회원가입/로그인/프로필 관리/비밀번호 찾기
- 헤더이름 : `BITHUMB-TECH`
```
사용자 토큰값
```


# 게시판
> 자유게시판/인증게시판/BEST게시판
- 기본 형식 : /board/{categoriId}
- categoriId : 자유 `1`, 인증 `2`, BEST `3`

## 자유게시판
- **전체 조회**
  - `GET /board/1`
  - Request
    * Header `사용자 정보`
  * Response
    - OK 200
    - List<BoardResponseDto>
      ```
      {

      }
      ```

# 코인

# 뉴스

