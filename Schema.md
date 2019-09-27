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
| gender_pref     | string    | from specific list: [m, f, none]            |
| topics**     | array    | polymorphic association                                                 |    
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



### therapists (seeded manually)
| column name     | data type | details                                                            |
|-----------------|-----------|--------------------------------------------------------------------|
| id              | integer   | not null, primary key                                              |
| email           | string    | not null, indexed, unique                                          |
| password_digest | string    | not null, indexed, unique                                          | 
| first_name      | string    | not null, minimum length 2                                         | 
| last_name       | string    | not null, minimum length 2, unique combo of first name & last name |
| phone_number    | integer   | not null, exact length of 10, indexed, unique                      | 
| bio             | text      | not null, minimum 20 characters                                    |  
| degree          | string    |                                                                    |
| gender          | string    | not null, from specific list                                       |  
| img_url          | string    |                                    |
| topics**     | array    | not null, at least 3, polymorphic association                                                |  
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
| chat_room_id | integer   | not null, foreign key  | 
| sender_id    | integer   | not null, foreign key  |
| receiver_id    | integer   | not null, foreign key  |
| created_at   | datetime  | not null                        | 
| updated_at   | datetime  | not null                        | 


### topic
| column name  | data type | details  |
|--------------|-----------|----------|
| id           | integer   | not null | 
| topic       | string  | not null| 
| userable_id       | integer  |indexed | 
| userable_type       | string  | patient/ therapist| 
| created_at   | datetime  | not null |  
| updated_at   | datetime  | not null |   

* userable_id is the id of the patient or therapist 
* topic belongs to a patient and a therapist to create a match

associations: 
* has many patients 
* has many therapists 

### notes
| column name  | data type | details  |  
|--------------|-----------|----------|
| id           | integer   | not null | 
| therapist_id     | integer  | not null, foreign key|
| chatroom_id     | integer  | not null, foreign key|  
| body     | text  | | 
| created_at   | datetime  | not null |
| updated_at   | datetime  | not null |

* index on notebook_id
* index on therapist_id

Open Questions:
- Get tutorial on web hooks and evernote rich text editing 
- Do I need table for matches?
- How should I save ids, should I differentiate ids for therapists, patients, messages and chatrooms?
   
 
