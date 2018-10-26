# Table 생성

![ERD](https://i.postimg.cc/c4cDytXr/erd.png)

- member(회원) —> '회원'과 '권한'은 다대다 관계
```sql
CREATE TABLE member (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    name varchar(20),      -- 회원가입 시 입력한 ID
    email varchar(20),
    password varchar(20),
    UNIQUE (name)
);
```

- permission(권한)
```sql
CREATE TABLE permission (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    name varchar(20)
);
```

- member_permission(member-permission pivot table)
```sql
CREATE TABLE member_permission (
    member_id bigint(20) NOT NULL,
    permission_id bigint(20) NOT NULL,
    PRIMARY KEY (`permission_id`, `member_id`),
    FOREIGN KEY (member_id) REFERENCES member(id),
    FOREIGN KEY (permission_id) REFERENCES permission(id)
);
```

- category(게시판 종류)
```sql
CREATE TABLE category (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    name varchar(20)
);
```

- board(게시글, 답글) —> board_body와 1:1 관계
```sql
CREATE TABLE board (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    origin_id bigint(20),  -- 어떤 글에 대한 답글인지
    depth bigint(20),      -- For indentation
    reply_seq bigint(20),  -- 같은 depth인 답글끼리의 순서
    category bigint(20),  -- 게시판 종류
    member_id bigint(20),  -- 작성자 id
    title varchar(100),    -- 글 제목
    reg_date date,         -- 작성일
    ipaddr varchar(20),    -- 작성자의 IP 주소
    FOREIGN KEY (member_id) REFERENCES member(id),
    FOREIGN KEY (category) REFERENCES category(id)
);
```

- board_body(본문 내용) —> 상세보기 할때만 사용
```sql
CREATE TABLE board_body (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    board_id bigint(20) NOT NULL,
    content longtext,  -- 게시글 본문 내용
    FOREIGN KEY (board_id) REFERENCES board(id),
    UNIQUE (board_id)
);
```

- comment(댓글)
```sql
CREATE TABLE comment (
    id bigint(20) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    board_id bigint(20),          -- 어떤 게시글에 대한 댓글인지
    parent_comment_id bigint(20), -- parent_comment_id가 NULL이면 댓글, NULL이 아니면 대댓글
    seq bigint(20),               -- 한 댓글에 대한 대댓글끼리의 순서
    member_id bigint(20),         -- 어떤 member가 작성한 댓글인지
    content text,                 -- 댓글 내용
    ipaddr varchar(20),           -- 작성자의 IP 주소
    reg_date date,                -- 댓글 작성일
    FOREIGN KEY (member_id) REFERENCES member(id),
    FOREIGN KEY (board_id) REFERENCES board(id),
    FOREIGN KEY (parent_comment_id) REFERENCES comment(id)
);
```

- ~~file(파일 업로드 —> 추후 고민)~~


