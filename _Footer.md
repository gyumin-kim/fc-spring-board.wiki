```sql
member
insert into member(id,name,password,email)values(null,'이지리얼',6698,'cococopab@naver.com');
```
```sql
board sample data
insert into board(id,origin_id,depth,reply_seq,category,member_id,title,reg_date,ipaddr)values(null,1,0,0,'1',19,'오늘 참 날씨 좋다잉',now(),'111.394.343.110');

insert into board(id,origin_id,depth,reply_seq,category,member_id,title,reg_date,ipaddr)values(null,7,0,0,'1',20,'저 오늘 가입 했습니다',now(),'111.394.343.110.33')

insert into board(id,origin_id,depth,reply_seq,category,member_id,title,reg_date,ipaddr)values(null,8,0,0,'1',21,'행님들 저 오늘 군대 값니다ㅠㅠㅠ',now(),'100.394.343.110.33');

insert into board(id,origin_id,depth,reply_seq,category,member_id,title,reg_date,ipaddr)values(null,9,0,0,'1',22,'저 오늘부로 알바 한달 남았어요!! 축하부탁드릴꼐요',now(),'144.394.343.110.33');

insert into board(id,origin_id,depth,reply_seq,category,member_id,title,reg_date,ipaddr)values(null,10,0,0,'1',23,'오늘 점심 뭐냐...',now(),'144.395.343.110.33');
                           .
                           .
                           .
mysql> insert into board(id,origin_id,depth,reply_seq,category,member_id,title,reg_date,ipaddr)values(null,12,0,0,'1',25,'님들 저 오늘 레벨업 했는데 무슨 스킬 찍어야할까요? 추천좀',now(),'145.395.343.33')
여기까지가 원글


board sql문에서 쿼리문에서 정리 쿼리
select * from board order by origin_id desc,reply_seq asc;
```