# 手順

以下のSQLを流す# 

```
create database if not exists movie_ranking
character set utf8mb4
collate utf8mb4_general_ci
;

create table if not exists movie_ranking.categories (
      id         int unsigned not null auto_increment primary key comment 'カテゴリーID'
    , name       varchar(255) not null                            comment 'カテゴリー名'
    , created_at datetime     not null default current_timestamp  comment '作成日'
    , updated_at datetime     not null default current_timestamp  comment '更新日'
)
engine InnoDB
character set utf8mb4
collate utf8mb4_general_ci
comment 'カテゴリー'
;

create table if not exists movie_ranking.movies (
      id          int unsigned not null auto_increment primary key comment '映画ID'
    , name        varchar(255) not null unique                     comment 'タイトル'
    , category_id int unsigned not null                            comment 'カテゴリーID' references movie_ranking.categories (id) on delete cascade
    , url         varchar(255) null                                comment '公式サイトのURL'
    , created_at  datetime     not null default current_timestamp  comment '作成日'
    , updated_at  datetime     not null default current_timestamp  comment '更新日'
    , index (category_id)
)
engine InnoDB
character set utf8mb4
collate utf8mb4_general_ci
comment '映画'
;

create table if not exists movie_ranking.users (
      id         int unsigned     not null auto_increment primary key comment 'ユーザーID'
    , password   varchar(255)     not null                            comment 'ログインパスワード'
    , role_code  tinyint unsigned not null default 2                  comment '1:管理者/2:一般'
    , name       varchar(255)     not null                            comment 'ユーザー名'
    , created_at datetime         not null default current_timestamp  comment '作成日'
    , updated_at datetime         not null default current_timestamp  comment '更新日'
)
engine InnoDB
character set utf8mb4
collate utf8mb4_general_ci
comment 'ユーザー'
;

create table if not exists movie_ranking.election_logs (
      id         int unsigned     not null auto_increment primary key comment '投票ID'
    , point      tinyint unsigned not null                            comment '1位:3ポイント/2位:2ポイント/3位:1ポイント'
    , movie_id   int unsigned     not null                            comment '映画ID' references movie_ranking.movies (id) on delete cascade
    , user_id    int unsigned     not null                            comment 'ユーザーID' references movie_ranking.users (id) on delete cascade
    , created_at datetime         not null default current_timestamp  comment '作成日'
    , updated_at datetime         not null default current_timestamp  comment '更新日'
    , index (movie_id)
    , index (user_id)
    , unique (point, user_id) comment '同一ユーザーは1位/2位/3位を一つずつしか選べない'
    , unique (movie_id, user_id) comment '同一ユーザーは同一映画に複数投票できない'
)
engine InnoDB
character set utf8mb4
collate utf8mb4_general_ci
comment '投票記録'
;

create user if not exists
    'movie_ranking_user'@'localhost'
identified with
    mysql_native_password
by
    'movie_ranking_pass'
;

grant
    all privileges
on
    movie_ranking.*
to
    'movie_ranking_user'@'localhost'
with
    grant option
;
```
