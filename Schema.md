### patients
| column name     | data type | details                                    |   |   |
|-----------------|-----------|--------------------------------------------|---|---|
| id              | integer   | not null, primary key                      |   |   |
| email           | string    | not null, indexed, unique                  |   |   |
| password_digest | string    | not null, indexed, unique                  |   |   |
| nickname        | string    | not null, minimum 6 chars, unique, indexed |   |   |
| over_age_13     | boolean   | not null                                   |   |   |
| session_token   | string    | not null, indexed, unique                  |   |   |
| state           | string    | from specific list                         |   |   |
| specialties       | string    | from specific list                         |   |   |
| confidence      | integer   | in range 0 to 10                           |   |   |
| gender_pref     | string    | from specific list: [m, f, none            |   |   |
| created_at      | datetime  | not null                                   |   |   |
| updated_at      | datetime  | not null                                   |   |   |

index patients on:
* email
* nickname
* session_token
* password_digest 

### therapists
| column name     | data type | details                                                            |   |   |
|-----------------|-----------|--------------------------------------------------------------------|---|---|
| id              | integer   | not null, primary key                                              |   |   |
| email           | string    | not null, indexed, unique                                          |   |   |
| password_digest | string    | not null, indexed, unique                                          |   |   |
| first_name      | string    | not null, minimum length 2                                         |   |   |
| last_name       | string    | not null, minimum length 2, unique combo of first name & last name |   |   |
| phone_number    | integer   | not null, exact length of 10, indexed, unique                      |   |   |
| licensed_states | string    | not null, minimum of 1 selection, from a specific list             |   |   |
| bio             | text      | not null, minimum 20 characters                                    |   |   |
| degree          | string    |                                                                    |   |   |
| gender          | string    | not null, from specific list                                       |   |   |
| specialties     | string    | from specific list                                                 |   |   |
| session_token   | string    | not null, indexed, unique                                          |   |   |
| created_at      | datetime  | not null                                                           |   |   |
| updated_at      | datetime  | not null                                                           |   |   |

Index therapists on:
* combo of first name & last name
* phone number
* email
* password_digest
* session_token 

### chat_room 
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| patient_id   | integer   | not null |   |   |
| therapist_id | integer   | not null |   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

### messages
| column name  | data type | details                         |   |   |
|--------------|-----------|---------------------------------|---|---|
| id           | integer   | not null, primary key           |   |   |
| body         | string    | not null, minimum length 1      |   |   |
| chat_room_id | integer   | not null, indexed, foreign key  |   |   |
| sender_id    | integer   | not null, indexed, foreign key  |   |   |
| receiver_id  | integer   | not null, indexed, foreign key  |   |   |
| created_at   | datetime  | not null                        |   |   |
| updated_at   | datetime  | not null                        |   |   |

### states
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| state        | string  | not null|   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

### state_joins
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| state_id     | integer  | not null|   |   |
| patient_id     | integer  | not null|   |   |
| therapist_id     | integer  | not null|   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

### specialties
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| specialties        | string  | not null|   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

### specialty_joins
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| specialty_id     | integer  | not null|   |   |
| patient_id     | integer  | not null|   |   |
| therapist_id     | integer  | not null|   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

index on: 
* [specialty_id, patient_id, therapist_id]

### match_percentages
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| patient_id     | integer  | not null|   |   |
| therapist_id     | integer  | not null|   |   |
| percentage     | integer  | not null|   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

Open Questions:
* How do I make each chat room private? 
* Therapists have many chat rooms but patients can only belong to one, should I make this a bonus feature and just set up a 1:1 relationship for now?
* How do I calculate therapist matches based on state, gender, specialties?  Give each different weighting a calculated percentage?

 

