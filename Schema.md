Database Schema

## users
|  column name    |   data type   |  details                |
| --------------- | ------------- | -----------------------
| id              | integer       |  not null, primary key  |
| username        | string        |  not null               |
| email           | string        |  not null               |
| password_digest | string        |  not null               |
| session_token   | string        |  not null               |
| created_at      | datetime      |  not null               |
| updated_at      | datetime      |  not null               |

## tasks
|  column name    |   data type   |  details                |
| --------------- | ------------- | -----------------------
| id              | integer       |  not null, primary key  |
| title           | string        |  not null               |
| body            | text          |  not null               |
| author_id       | integer       |  not null               |
| created_at      | datetime      |  not null               |
| updated_at      | datetime      |  not null               |

## lists
|  column name    |   data type   |  details                |
| --------------- | ------------- | -----------------------
| id              | integer       |  not null, primary key  |
| task_id         | integer       |  not null               |
| author_id       | integer       |  not null               |
| created_at      | datetime      |  not null               |
| updated_at      | datetime      |  not null               |

