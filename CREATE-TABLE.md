# Table 생성

![ERD](https://i.postimg.cc/2S5wMpCg/erd.png)

- member(회원) —> '회원'과 '권한'은 다대다 관계
```sql
CREATE TABLE member (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    name varchar(20),
    password varchar(20)
);
```

- permission(권한)
```sql
CREATE TABLE permission (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    name varchar(20)
);
```

- member_permission
```sql
CREATE TABLE member_permission (
    member_id bigint(20) NOT NULL,
    permission_id bigint(20) NOT NULL,
    PRIMARY KEY (`permission_id`, `member_id`),
    FOREIGN KEY (member_id) REFERENCES member(id),
    FOREIGN KEY (permission_id) REFERENCES permission(id)
);
```

- board(게시글, 답글) —> content와 1:1 관계
```sql
CREATE TABLE board (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    origin_id bigint(20),
    depth bigint(20),
    reply_order bigint(20),
    category varchar(20),
    member_id bigint(20),
    title varchar(100),
    reg_date date,
    FOREIGN KEY (member_id) REFERENCES member(id)
);
```

- board_body(본문 내용) —> 상세보기 할때만 사용
```sql
CREATE TABLE board_body (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    board_id bigint(20) NOT NULL,
    content longtext,
    FOREIGN KEY (board_id) REFERENCES board(id),
    UNIQUE (board_id)
);
```

- comment(댓글)
```sql
CREATE TABLE comment (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    member_id bigint(20),
    board_id bigint(20),
    content text,
    reg_date date,
    FOREIGN KEY (member_id) REFERENCES member(id),
    FOREIGN KEY (board_id) REFERENCES board(id)
);
```

- ~~file(파일 업로드 —> 추후 고민)~~
  


















