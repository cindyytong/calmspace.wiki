### patient
| column name     | data type | details                                    |   |   |
|-----------------|-----------|--------------------------------------------|---|---|
| id              | integer   | not null, primary key                      |   |   |
| email           | string    | not null, indexed, unique                  |   |   |
| password_digest | string    | not null, indexed, unique                  |   |   |
| nickname        | string    | not null, minimum 6 chars, unique, indexed |   |   |
| session_token   | string    | not null, indexed, unique                  |   |   |
| created_at      | datetime  | not null                                   |   |   |
| updated_at      | datetime  | not null                                   |   |   |
### therapist

### message

### preferences (questions for patients)

### qualifications (questions for therapists) 
