- 게시판 목록 보기
```sql
SELECT id, member_id, title, reg_date FROM board WHERE category=:category;
```

- 로그인
```sql
SELECT password FROM member WHERE name=:name;
```

- 회원가입
```sql
INSERT INTO member (id, name, password) VALUES (null, :id, :password);
INSERT INTO member_permission (member_id, permission_id) VALUES (:member_id, :permission_id);
```

- 회원 정보
```sql
SELECT name, password FROM member;
```

- 게시글 조회
이름
```sql
SELECT b.id, m.name, b.title, b.reg_date FROM board AS b, member AS m WHERE category=:category and b.member_id=:m.id;
```
제목

내용

제목+내용



- 게시물 상세보기
```slq
SELECT b.id, b.origin_id, b.depth, b.reply_seq, b.category, b.member_id, b.title, b.reg_date, bb.content FROM board AS b JOIN board_body AS bb ON b.id=bb.id;
```

- 게시물 저장
```sql
INSERT INTO board (id, origin_id, depth, reply_seq, category, member_id, title, reg_date) VALUES (null, :origin_id, :depth, :reply_seq, :category, :member_id, :title, NOW());
INSERT INTO board_body (id, board_id, content) VLAUES (null, :board_id, :content);
```

- 게시물 수정
```sql
UPDATE board SET title=:title, reg_date=NOW() WHERE member_id=:member_id;
UPDATE board_body SET content WHERE member_id=:member_id;
```
{ UPDATE board AS b, board_body AS bb SET b.title=:b.title, b.reg_date=NOW(), bb.content=bb.content WHERE b.member_id=:b.member_id; }


- 게시물 삭제
```sql
DELETE FROM board WHERE id=:id CASECADE;
```

- 댓글 저장
```sql
INSERT INTO comment (id, board_id, parent_comment_id, seq, member_id, content, reg_date) VALUES (null, :board_id, :parent_comment_id, :seq, :member_id, :content, NOW());
```

- 댓글 수정
```sql
UPDATE comment SET content=:content, reg_date=:reg_date WHERE member_id=:member_id;
```

- 댓글 삭제
```sql
DELETE FROM comment WHERE id=:id;
```