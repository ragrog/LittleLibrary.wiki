## データベースの構成
```sql
CREATE TABLE reviews
(users_id     INT      NOT NULL     COMMENT 'ユーザーID',
 book_info_id INT      NOT NULL     COMMENT '図書情報ID',
 evaluation   TINYINT  NOT NULL     COMMENT '評価1~5',
 sentence     TEXT     ,
 created      DATETIME DEFAULT NULL COMMENT '作成日',
 modified     DATETIME DEFAULT NULL COMMENT '更新日',
 PRIMARY KEY (users_id,book_info_id)) COMMENT = 'レビュー';
```