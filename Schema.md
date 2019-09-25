### patient
| column name     | data type | details                                    |   |   |
|-----------------|-----------|--------------------------------------------|---|---|
| id              | integer   | not null, primary key                      |   |   |
| email           | string    | not null, indexed, unique                  |   |   |
| password_digest | string    | not null, indexed, unique                  |   |   |
| nickname        | string    | not null, minimum 6 chars, unique, indexed |   |   |
| session_token   | string    | not null, indexed, unique                  |   |   |
| state           | string    | not null, from specific list               |   |   |
| created_at      | datetime  | not null                                   |   |   |
| updated_at      | datetime  | not null                                   |   |   |

index patients on:
* email
* nickname
* session_token
* password_digest 

### therapist
| column name     | data type | details                                                            |   |   |
|-----------------|-----------|--------------------------------------------------------------------|---|---|
| id              | integer   | not null, primary key                                              |   |   |
| email           | string    | not null, indexed, unique                                          |   |   |
| password_digest | string    | not null, indexed, unique                                          |   |   |
| first_name      | string    | not null, minimum length 2                                         |   |   |
| last_name       | string    | not null, minimum length 2, unique combo of first name & last name |   |   |
| phone_number    | integer   | not null, exact length of 10, indexed, unique                      |   |   |
| licensed_states | string    | not null, minimum of 1 selection, from a specific list             |   |   |
| session_token   | string    | not null, indexed, unique                                          |   |   |
| created_at      | datetime  | not null                                                           |   |   |
| updated_at      | datetime  | not null                                                           | 

Index therapists on:
* combo of first name & last name
* phone number
* email
* password_digest
* session_token 


### chats 
| column name | data type | details  |   |   |
|-------------|-----------|----------|---|---|
| id          | integer   | not null |   |   |
| created_at  | date time | not null |   |   |
| updated_at  | date time | not null |   |   |
|             |           |          |   |   |
### chat_members 
| column name  | data type | details          |   |   |
|--------------|-----------|------------------|---|---|
| chat_id      | integer   | not null         |   |   |
| patient_id   | integer   | not null, unique |   |   |
| therapist_id | integer   | not null         |   |   |
| created_at   | datetime  | not null         |   |   |
| updated_at   | datetime  | not null         |   |   |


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

Add index on:
* patient => each patient can only be part of one chat
* [patient, therpist] combo => patient and therapist should not be matched again 
Open questions:
* For messages, how do I determine who the sender/ receiver is? 
