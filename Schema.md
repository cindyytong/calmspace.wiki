### patients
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
| gender          | string    |                                                                    |   |   |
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

Question:
* How do I make it private?
* Therapists have many chat rooms but patients can only belong to one
 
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

Question: Do I need to specify if the author is a patient or therapist? 

### patient_preferences

### therapist_specialties
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| therapist_id | integer   | not null, foreign key |   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

index on: 
* [doctor_id, specialty_id]
* [specialty_id]

### specialties 
| column name  | data type | details  |   |   |
|--------------|-----------|----------|---|---|
| id           | integer   | not null |   |   |
| name         | string    | not null |   |   |
| created_at   | datetime  | not null |   |   |
| updated_at   | datetime  | not null |   |   |

Index of: 
* name

### patient to therapist matches

### therapist patients 

### patient therapists

Add index on:
* patient => each patient can only be part of one chat
* [patient, therpist] combo => patient and therapist should not be matched again 
Open questions:
* For messages, how do I determine who the sender/ receiver is? 
