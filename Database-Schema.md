## Diagram

![showboat-db-schema-v1](https://i.ibb.co/jDRPyCb/showboat-db-schema-v1.png)

## Tables

### Users

| ColumnName      | DataType      | Details                   |
| --------------- | ------------- | ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string        | not null                  |
| email           | string        | unique, not null, indexed |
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