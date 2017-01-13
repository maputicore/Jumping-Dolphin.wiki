# 学生 students

|     論理名     |   物理名    |   データ型   | オプション |
|----------------|-------------|--------------|------------|
| メールアドレス | email       | varchar(255) | not null   |
| パスワード     | password    | text         | not null   |
| 名前           | name        | text         | not null   |
| 自己紹介       | description | text         |            |
| 登録日         | created_at  | datetime     |            |
| 更新日         | updated_at  | datetime     |            |

# 先生 teachers

|     論理名     |   物理名    |   データ型   | オプション |
|----------------|-------------|--------------|------------|
| メールアドレス | email       | varchar(255) | not null   |
| パスワード     | password    | text         | not null   |
| 名前           | name        | text         | not null   |
| 自己紹介       | description | text         |            |
| 登録日         | created_at  | datetime     |            |
| 更新日         | updated_at  | datetime     |            |

# 授業 lessons

|  論理名  |   物理名    | データ型 | オプション |
|----------|-------------|----------|------------|
| 先生ID   | teacher_id  | integer  | not null   |
| 授業名   | name        | text     | not null   |
| 授業内容 | description | text     |            |
| 開始時間 | start_time  | datetime | not null   |
| 開始時間 | finish_time  | datetime | not null   |
| 登録日   | created_at  | datetime |            |
| 更新日   | updated_at  | datetime |            |

# 授業参加 lessons_students

|  論理名  |   物理名   | データ型 | オプション |
|----------|------------|----------|------------|
| 授業ID   | teacher_id | integer  | not null   |
| 学生ID   | student_id | text     | not null   |
| 参加予定 | is_join    | tinyint  |            |