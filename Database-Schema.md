## Diagram

![](https://raw.githubusercontent.com/nathanblaz/showboat-group-project/main/documentation/showboat-db-schema-v4.png)

## Tables

### Users

| ColumnName      | DataType      | Details                   |
| --------------- | ------------- | ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string(40)    | not null                  |
| email           | string(255)   | unique, not null          |
| avatar          | string(1000)  |                           |
| hashed_password | string(255)   | not null                  |
| createdAt       | timestamp     | not null                  |
| updatedAt       | timestamp     | not null                  |

### Albums

| ColumnName  | DataType     | Details               |
| ----------- | ------------ | --------------------- |
| id          | integer      | not null, primary key |
| title       | string(100)  | not null              |
| description | text         | not null              |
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
| title      | string(100)  | not null              |
| caption    | text         |                       |
| image_url  | string(1000) | not null              |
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

| ColumnName | DataType    | Details               |
| ---------- | ----------- | --------------------- |
| id         | integer     | not null, primary key |
| name       | string(50)  | unique                |

### Tags_photos_join

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| photo_id   | integer  | foreign key           |
| tag_id     | integer  | foreign key           |
