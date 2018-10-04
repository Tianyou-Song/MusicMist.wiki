# Database Schema 

## songs 

| column name  | data type | details              | 
|--------------|-----------|----------------------|
| `id`         | integer   | not null, primary key|
| `title`      | string    | not null, indexed    |
| `artist_id`  | integer   | indexed, foreign key |  
| `created_at` | datetime  | not null             |
| `updated_at` | datetime  | not null             |
