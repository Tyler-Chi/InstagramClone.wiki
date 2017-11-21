**Users**

| column name  | data type | details |
| ------------- | ------------- | ----------- |
| id           | integer  | not null, primary key |
| username        | string  | not null |
| email  | string | not null, indexed |
| img_url  | string | indexed(not necessary, should have default |
| password_digest  | string | not null, indexed |
| session_token  | string | not null, indexed, unique |
| created_at  | datetime | not null |
|updated_at | datetime | not null|


**posts**

| column name  | data type | details |
| ------------- | ------------- | ----------- |
| id           | integer  | not null, primary key |
| description  | string | not null, indexed |
| img_url  | string | indexed |
| author_id | integer | not null, indexed, foreign_key |
| created_at  | datetime | not null |
|updated_at | datetime | not null|


**likes**

| column name  | data type | details |
| ------------- | ------------- | ----------- |
| id           | integer  | not null, primary key |
| user_id  | integer | not null, indexed, foreign_key |
| post_id  | integer | not null, indexed, foreign_key |
| created_at  | datetime | not null |
|updated_at | datetime | not null|

**follows**

| column name  | data type | details |
| ------------- | ------------- | ----------- |
| id           | integer  | not null, primary key |
| follower_id  | integer | not null, indexed, foreign_key |
| followee_id  | integer | not null, indexed, foreign_key |
| created_at  | datetime | not null |
|updated_at | datetime | not null|





**comments(optional)**

| column name  | data type | details |
| ------------- | ------------- | ----------- |
| id           | integer  | not null, primary key |
| comment_string | integer  | not null, primary key |
| writer_id  | integer | not null, indexed, foreign_key |
|  post_id | integer | not null, indexed, foreign_key |
| created_at  | datetime | not null |
|updated_at | datetime | not null|