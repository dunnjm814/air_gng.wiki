# Database

### Users
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userName`     |string       |not null, unique          |
|`email`        |string       |not null, unique          |
|`hashPass`     |string       |not null, unique          |