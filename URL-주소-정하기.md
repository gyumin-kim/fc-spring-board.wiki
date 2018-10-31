########준형이가 준 사진보고 만들어봤는데요! 그 사진에서 상세보기 페이지에서 수정이랑  
########답글 버튼을 누르면 같은 페이지로 들어가는거 떄문에 답글페이지는 따로 안했습니다.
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

