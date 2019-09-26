(*) represents associations

### patients
| column name     | data type | details                                    |  
|-----------------|-----------|--------------------------------------------|
| id              | integer   | not null, primary key                      | 
| email           | string    | not null, indexed, unique                  |
| password_digest | string    | not null, indexed, unique                  |
| nickname        | string    | not null, minimum 6 chars, unique, indexed | 
| over_age_13     | boolean   | not null                                   | 
| session_token   | string    | not null, indexed, unique                  |  
| state           | string    | from specific list                         | 
| specialties       | string    | from specific list                       |   
| gender_pref     | string    | from specific list: [m, f, none]            |    
| therapist_matches* | array    | length 3        |   
| current_therapist* | integer    | indexed, foreign key, must be in therapist matches         |
| chat_room              | integer   | foreign key                     | 
| created_at      | datetime  | not null                                   |  
| updated_at      | datetime  | not null                                   |  

index patients on:
* email
* nickname
* session_token
* password_digest 

associations:
* has many therapist matches (3 matches)
* belongs to current_therapist
* has a chat_room 
* has many sent_messages through a chat_room
* has many received_messages through a chat_room


### therapists
| column name     | data type | details                                                            |
|-----------------|-----------|--------------------------------------------------------------------|
| id              | integer   | not null, primary key                                              |
| email           | string    | not null, indexed, unique                                          |
| password_digest | string    | not null, indexed, unique                                          | 
| first_name      | string    | not null, minimum length 2                                         | 
| last_name       | string    | not null, minimum length 2, unique combo of first name & last name |
| phone_number    | integer   | not null, exact length of 10, indexed, unique                      | 
| licensed_states | string    | not null, minimum of 1 selection, from a specific list             |  
| bio             | text      | not null, minimum 20 characters                                    |  
| degree          | string    |                                                                    |
| gender          | string    | not null, from specific list                                       |  
| specialties     | string    | from specific list                                                 |  
| patient_matches*     | array   | array of foreign keys, default []                                                | 
| current_patients*     | array    | array of foreign keys that must exist in patient_matches, default []                                                |
| chat_rooms             | array   | array of foreign keys                    | 
| session_token   | string    | not null, indexed, unique                                          |  
| created_at      | datetime  | not null                                                           | 
| updated_at      | datetime  | not null                                                           |  

Index therapists on:
* combo of first name & last name
* phone number
* email
* password_digest
* session_token 

associations:
* has many patient_matches
* has many current patients 
* has many chat_rooms (this number should match number of current patients)  
* has many sent_messages through chat_rooms
* has many received_messages through chat_rooms

### chat_rooms 
| column name  | data type | details  | 
|--------------|-----------|----------|
| id           | integer   | not null | 
| patient_id   | integer   | not null, foreign key |
| therapist_id | integer   | not null, foreign key |  
| message_ids | array   | foreign keys | 
| created_at   | datetime  | not null | 
| updated_at   | datetime  | not null |

### messages
| column name  | data type | details                         | 
|--------------|-----------|---------------------------------|
| id           | integer   | not null, primary key           |
| body         | string    | not null, minimum length 1      |
| chat_room_id | integer   | not null, indexed, foreign key  | 
| sender_id    | integer   | not null, indexed, foreign key  |
| created_at   | datetime  | not null                        | 
| updated_at   | datetime  | not null                        | 

association: 
* receiver_id through chat_room_id 

### states
| column name  | data type | details  |
|--------------|-----------|----------|
| id           | integer   | not null |
| state        | string  | not null, unique| 
| resident_patients     | array  | foreign key, default []| 
| licensed_therapists    | array  | foreign key, default []| 
| created_at   | datetime  | not null | 
| updated_at   | datetime  | not null | 

associations:
* has many resident_patients  
* has many licensed_therapists

index on:
* state name


### specialties
| column name  | data type | details  |
|--------------|-----------|----------|
| id           | integer   | not null | 
| keyword        | string  | not null| 
| patients       | array  | foreign key, default []| 
| therapists       | array  | foreign key, default []| 
| created_at   | datetime  | not null |  
| updated_at   | datetime  | not null |   

associations: 
* has many patients 
* has many therapists 

### match_percentages
| column name  | data type | details  |  
|--------------|-----------|----------|
| id           | integer   | not null | 
| patient_id     | integer  | not null|
| therapist_id     | integer  | not null|  
| percentage     | integer  | not null| 
| created_at   | datetime  | not null |
| updated_at   | datetime  | not null |

Open Questions:
* Therapist vs. patient
- For MVP should I simplify and make the therapist dashboard same as user (i.e. they only have one chatroom at a time), their sign up flow will still be different.  

* Matching:
- should I simplify and only make available in NY (remove the state table) for MVP?
- Do I need match % table? 
- How do I calculate therapist matches based on state, gender, specialties?  Give each different weighting a calculated percentage?
- How do I represent therapist matches versus selected therapist for patient? 

* Chatrooms
- How do I make each chat room private? Each patient and therapist will be assigned to one chatroom. 
- Therapists have many chat rooms but patients can only belong to one, should I make this a bonus feature and just set up a 1:1 relationship for now?
- Do I need to differentiate send/ received messages and should this be stored on user or in chat_room?

* IDs
- How should I save ids, should I differentiate ids for therapists, patients, messages and chatrooms?
   
 
