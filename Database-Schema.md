## Diagram

![showboat-db-schema-v2](https://i.ibb.co/rZMq1Jd/showboat-db-schema-v2.png)

## Tables

### Users

| ColumnName      | DataType      | Details                   |
| --------------- | ------------- | ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string        | not null                  |
| email           | string        | unique, not null          |
| avatar          | string        |                           |
| hashed_password | string.binary | not null                  |
| createdAt       | timestamp     | not null                  |
| updatedAt       | timestamp     | not null                  |

### Albums

| ColumnName  | DataType     | Details               |
| ----------- | ------------ | --------------------- |
| id          | integer      | not null, primary key |
| title       | varcharacter | not null              |
| description | varcharacter | not null              |
| user_id     | integer      | foreign key           |

### Albums_photos_join

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| album_id   | integer  | foreign key           |
| photo_id   | integer  | foreign key           |

### Photos

| ColumnName | DataType     | Details               |
| ---------- | ------------ | --------------------- |
| id         | integer      | not null, primary key |
| title      | varcharacter | not null              |
| caption    | varcharacter |                       |
| image_url  | varcharacter | not null              |
| user_id    | integer      | foreign key           |
| date_taken | date         |                       |
| created_at | timestamp    | not null              |
| updated_at | timestamp    | not null              |

### Comments

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| comment    | text     |                       |
| photo_id   | integer  | foreign key           |
| user_id    | integer  | foreign key           |
| createdAt  | timestamp| not null              |
| updatedAt  | timestamp| not null              |

### Tags

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| name       | varchar  |                       |

### Tags_photos_join

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| photo_id   | integer  | foreign key           |
| tag_id     | integer  | foreign key           |
