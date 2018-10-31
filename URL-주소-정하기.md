## MemberService
- 로그인하기
  - id로 name 찾기
  - name으로 password 찾기 (**--> 어떤 화면에서 쓰려던 기능이었지?**)
  - id로 member 찾기
  - name으로 member 찾기
- 회원가입하기
- 회원정보 수정하기

## BoardService
- 특정 category의 모든 글 list 보여주기
- 특정 category, 특정 작성자(member)의 모든 글 list 보여주기
- 특정 category, 특정 제목(title)의 모든 글 list 보여주기
- 특정 category, 특정 내용(content)의 모든 글 list 보여주기
- 특정 category, 특정 제목(title) 혹은 내용(content)의 모든 글 list 보여주기  
↳ 일단은 이렇게 모든 service 메소드를 따로따로 구현한 뒤, 글 list를 보여주는 service 메소드는 하나만 만들고 매개변수에 따라 각각 다른 dao 메소드를 호출하는 방식으로 코드를 간결하게 만들 수 있을지 고민하자.
- (list에서 특정 글 클릭 시) 특정 글의 상세페이지 보여주기
- 글쓰기
- 글 수정하기
- **글 삭제하기**
- 답글 달기

## CommentService
- 댓글 달기
- 댓글 수정하기
- 댓글 삭제하기

<br><br><br><br><br><br><br><br><br><br><br>
---

준형이가 준 사진보고 만들어봤는데요! 그 사진에서 상세보기 페이지에서 수정이랑  
답글 버튼을 누르면 같은 페이지로 들어가는거 떄문에 답글페이지는 따로 안했습니다.
========  
**커버 페이지(/)** `cover.jsp`  
               _if(로그인 ok){  
                게시판 목록   
               }else{  
                로그인 화면  
               }_  
                   --->그 세션으로 하면 되지않을까요?  
**로그인 페이지(/login)** `login.jsp`  

**회원가입 페이지(/signup)** `signup.jsp`  

**해당 게시판 페이지(/boards=id)** `boards.jsp`  

**상세보기 페이지(/board/detail=id)** `detail.jsp`  

**상세보기에서 글 수정페이지(/board/detail/modify)** `modify.jsp`  



