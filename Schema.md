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
| column name     | data type | details                                                            |   |   |
|-----------------|-----------|--------------------------------------------------------------------|---|---|
| id              | integer   | not null, primary key                                              |   |   |
| email           | string    | not null, indexed, unique                                          |   |   |
| password_digest | string    | not null, indexed, unique                                          |   |   |
| first name      | string    | not null, minimum length 2                                         |   |   |
| last name       | string    | not null, minimum length 2, unique combo of first name & last name |   |   |
| phone number    | integer   | not null, exact length of 10, indexed, unique                      |   |   |
| licensed_state  | string    | not null, minimum of 1 selection                                   |   |   |
| session_token   | string    | not null, indexed, unique                                          |   |   |
| created_at      | datetime  | not null                                                           |   |   |
| updated_at      | datetime  | not null                                                           | 
### message
| column name  | data type | details                         |   |   |
|--------------|-----------|---------------------------------|---|---|
| id           | integer   | not null, primary key           |   |   |
| body         | string    | not null, minimum length 1      |   |   |
| patient_id   | integer   | not null, indexed, foreign key  |   |   |
| therapist_id | integer   | not null, indexed, foreign key  |   |   |
| created_at   | datetime  | not null                        |   |   |
| updated_at   | datetime  | not null                        |   |   |

### preferences (questions for patients)

### qualifications (questions for therapists) 

### patient to therapist matches

### therapist patients 

### patient therapists
Open questions:
* For messages, how do I determine who the sender/ receiver is? 
