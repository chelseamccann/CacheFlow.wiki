# Database Schema

## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| update_at       | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## tickers
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| symbol      | string    | not null, indexed, unique |
| name        | string    | not null, indexed, unique |
| price       | float     | not null                  |
| created_at  | datetime  | not null                  |
| update_at   | datetime  | not null                  |

* index on symbol, unique: true
* index on name, unique: true

## watch lists
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| ticker_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* user_id references users
* ticker_id references tickers

## transactions
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| number of shares | integer   | not null                       |
| user_id          | integer   | not null, indexed, foreign key |
| ticker_id        | integer   | not null, indexed, foreign key |
| portfolio_id     | integer   | not null, indexed, foreign key |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* user_id references users
* ticker_id references tickers
* portfolio_id references portfolios
* index on [:user_id, :portfolio_id], unique: true

## portfolios
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| buying_power | float     | not null                       |
| total_value  | float     | not null                       |
| user_id      | integer   | not null, indexed, foreign key |
| ticker_id    | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* user_id references users
* ticker_id references tickers