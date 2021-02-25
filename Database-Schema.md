# Database

### Users
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`          | int       | pk               |
| `first_name`   | varchar   | not null      |
|`last_name`     | varchar   | not null        |
| `user_name`   | varchar   | not null, unique |
| `email`       | varchar   | not null, unique |
| `hashpass`    | varchar   | not null, unique |
| `profile_pic` | varchar   |                  |
|`phone_number` | int       | unique           |

### Aircraft_Services
| Column Name         | Data Type | Constraints |
|---------------------|-----------|-------------|
| `id`                  | int       | pk        |
| `business_name`       | varchar   | not null  |
| `biz_image`           | varchar   | not null  |
| `description`         | varchar   |           |
| `aircraft`            | type      | not null  |
| `address`             | varchar   | not null  |
| `city`                | varchar   | not null  |
| `state`               | varchar   | not null  |
| `zip_code`            | integer   | not null  |
| `phone_number`        | varchar   | not null  |
| `lng`                 | float     | not null  |
| `lat`                 | float     | not null  |

### Booking
| Column Name          | Data Type | Constraints |
|----------------------|-----------|-------------|
| `id`                  | int       | pk          |
| `book_date`            | date      | not null    |
| `book_time`            | time      | not null    |
| `user_id`              | int       | fk          |
| `service_id`           | int       | fk          |
  * `user_id` references User.id on Users table
  * `service_id` references Aircraft_Services.id

### Reviews
| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| `id`          | int       | pk          |
| `rate`        | int       | not null    |
| `title`       | varchar   | not null    |
| `comment`     | text      |             |
| `user_id`     | int       | fk          |
| `service_id`  | int       | fk          |
  * `user_id` references User.id on Users table
  * `service_id` references Aircraft_Services.id

### Wish_List
| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| `id`          | int       | pk          |
| `title`       | varchar   | not null    |
| `description`     | text      |             |
| `user_id`     | int       | fk          |
| `service_id`  | int       | fk          |
  * `user_id` references User.id on Users table
  * `service_id` references Aircraft_Services.id

![Untitled](https://user-images.githubusercontent.com/71041585/108565257-9d679d00-72c1-11eb-83a9-b884e72c6b23.png)