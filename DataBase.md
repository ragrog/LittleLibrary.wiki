## データベースの構成
```sql
-- 図書情報
CREATE TABLE book_info  
(id               INT UNSIGNED AUTO_INCREMENT COMMENT 'id',
 title            VARCHAR(100) NOT NULL     COMMENT '図書タイトル',
 author           VARCHAR(100)              COMMENT '著者',
 thumbnail_name   VARCHAR(100)              COMMENT 'サムネイルの名前',
 publisher        VARCHAR(100)              COMMENT '出版社',
 publication_date DATE                      COMMENT '出版年',
 count            INT(3)                    COMMENT '冊数',
 isbn             VARCHAR(13)  NOT NULL     COMMENT 'ISBN',
 created          DATETIME     DEFAULT NULL COMMENT '作成日',
 modified         DATETIME     DEFAULT NULL COMMENT '更新日',
 PRIMARY KEY (id)) COMMENT = '図書情報';

 -- ユーザー
CREATE TABLE users
(id       INT UNSIGNED AUTO_INCREMENT COMMENT 'id',
 username VARCHAR(50)  NOT NULL     COMMENT 'ユーザーネーム',
 password VARCHAR(255) NOT NULL     COMMENT 'パスワード',
 created  DATETIME     DEFAULT NULL COMMENT '作成日',
 modified DATETIME     DEFAULT NULL COMMENT '更新日',
 PRIMARY KEY (id)) COMMENT = 'ユーザー';

-- 貸出
CREATE TABLE lend_info
(users_id      INT     NOT NULL COMMENT 'ユーザーID',
 book_info_id  INT     NOT NULL COMMENT '図書情報ID',
 lend_date     DATE             COMMENT '貸出日',
 return_date   DATE             COMMENT '返却予定日',
 is_revocation BOOLEAN NOT NULL COMMENT '失効フラグ0:有効 1:失効',
PRIMARY KEY (users_id,book_info_id)) COMMENT = '貸出';

-- 購入申請
CREATE TABLE purchase_requests
(users_id         INT          NOT NULL     COMMENT 'ユーザーID',
 book_info_id     INT          NOT NULL     COMMENT '図書情報ID',
 application_date DATE                      COMMENT '購入申請日',
 purchase_date    DATE                      COMMENT '購入日',
 created          DATETIME     DEFAULT NULL COMMENT '作成日',
 modified         DATETIME     DEFAULT NULL COMMENT '更新日',
 PRIMARY KEY (users_id,book_info_id)) COMMENT = '購入申請';

-- レビュー
CREATE TABLE reviews
(users_id     INT      NOT NULL     COMMENT 'ユーザーID',
 book_info_id INT      NOT NULL     COMMENT '図書情報ID',
 evaluation   TINYINT  NOT NULL     COMMENT '評価1~5',
 sentence     TEXT     ,
 created      DATETIME DEFAULT NULL COMMENT '作成日',
 modified     DATETIME DEFAULT NULL COMMENT '更新日',
 PRIMARY KEY (users_id,book_info_id)) COMMENT = 'レビュー';
```