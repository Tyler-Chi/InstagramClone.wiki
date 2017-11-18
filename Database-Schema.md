**Users**

| column name  | data type | details |
| ------------- | ------------- | ----------- |
| id           | integer  | not null, primary key |
| email  | string | not null, indexed |
| img_url  | string | indexed(not necessary, should have default |
| password_digest  | string | not null, indexed |
| session_token  | string | not null, indexed, unique |
| created_at  | datetime | not null |
|updated_at | datetime | not null|