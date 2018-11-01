# Service
*Service에서는 사용자가 사용할 기능 단위로 메소드를 나눈다.*

## MemberService
- 로그인하기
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

<br><br>
---

# URL 설계

![1](https://i.postimg.cc/MK8vk8Qw/1.png)
![2](https://i.postimg.cc/NMHfVNGL/2.png)
![3](https://i.postimg.cc/P5XJxzyF/3.png)
![4](https://i.postimg.cc/xTyqnFvz/4.png)
![5](https://i.postimg.cc/jjCj6xGH/5.png)
![6](https://i.postimg.cc/g052g9Wf/6.png)
![7](https://i.postimg.cc/1X15Zp4B/7.png)
![8](https://i.postimg.cc/Hn0WWVyg/8.png)



