# Non joins tables

### ```users``` (patients) 
| column name     | data type | details                                    |  
|-----------------|-----------|--------------------------------------------|
| id              | integer   | null: false, primary key                      | 
| email           | string    | null: false, indexed, unique                  |
| password_digest | string    | null: false, indexed, unique                  |
| username        | string    | null: false, minimum 6 chars, unique, indexed | 
| over_age_13     | boolean   | null: false                                   | 
| session_token   | string    | null: false, indexed, unique                  |   
| gender_pref     | string    | from specific list: [m, f, none], default: none            | 
| current_therapist_id | integer    | foreign key, must exist in therapist matches      |
| chat_room_id              | integer   | foreign key, must exist if current_therapist selected                     | 
| created_at      | datetime  | not null                                   |  
| updated_at      | datetime  | not null                                   |  

index users on:
* email
* username
* session_token
* password_digest 

associations:
* belongs to current_therapist
* has a chat_room 

* Will not save therapist matches to database although they will be shown to the user  

### ```therapists``` 
| column name     | data type | details                                                            |
|-----------------|-----------|--------------------------------------------------------------------|
| id              | integer   | null: false, primary key                                              |
| email           | string    | null: false, indexed, unique                                          |
| password_digest | string    | null: false, indexed, unique                                          | 
| first_name      | string    | null: false, minimum length 2                                         | 
| last_name       | string    | null: false, minimum length 2, unique combo of first name & last name |
| bio             | text      | null: false, minimum 20 characters                                    |  
| degree          | string    |                                                                    |
| gender          | string    | null: false, from specific list                                       |  
| img_url          | string    | provide default image placeholder                                   |

| session_token   | string    | null: false, not null, indexed, unique                                          |  
| created_at      | datetime  | null: false                                                           | 
| updated_at      | datetime  | null: false                                                           |  

Index therapists on:
* combo of first name & last name
* phone number
* email
* password_digest
* session_token 

associations:
* has many user_matches
* has many current_users 
* has many chat_rooms (this number should match number of current_users)  

### ```messages```
| column name  | data type | details                         | 
|--------------|-----------|---------------------------------|
| id           | integer   | null: false, primary key           |
| body         | string    | null: false, minimum length 1      |
| chat_room_id | integer   | null: false, foreign key  | 
| sender_id    | integer   | null: false, foreign key  |
| created_at   | datetime  | null: false                        | 
| updated_at   | datetime  | null: false                        | 

### ```topics```
| column name  | data type | details  |
|--------------|-----------|----------|
| id           | integer   | null: false | 
| title       | string  | null: false, unique| 
| created_at   | datetime  | not null |  
| updated_at   | datetime  | not null |   

* Index on title 

### ```notes```
| column name  | data type | details  |  
|--------------|-----------|----------|
| id           | integer   | null: false, primary key | 
| chat_room_id     | integer  | null: false, foreign key|
| therapist_id     | integer  | null: false, foreign key|  
| body     | text  | | 
| created_at   | datetime  | not null |
| updated_at   | datetime  | not null |

# Joins Tables 

### ```chat_rooms``` for therapists
| column name  | data type | details  | 
|--------------|-----------|----------|
| id           | integer   | not null | 
| user_id * is this needed?    | integer   | not null, foreign key |
| therapist_id | integer   | not null, foreign key |  
| note_id | integer   | foreign keys | 
| created_at   | datetime  | not null | 
| updated_at   | datetime  | not null |

* note_id belongs to a therapist

### ```matches```
| column name  | data type | details  |
|--------------|-----------|----------|
| id           | integer   | primary key, null:false | 
| user_id       | integer  |null: false, add_index | 
| therapist_id       | integer  |null: false, add_index | 
| created_at   | datetime  | not null |  
| updated_at   | datetime  | not null |   

### ```topic_interests``` Polymorphic Association 
| column name  | data type | details  |
|--------------|-----------|----------|
| id           | integer   | null: false | 
| topic_id       | integer  | null: false, foreign key | 
| userable_id       | integer  |null: false, foreign key | 
| userable_type       | string  | user/ therapist| 
| created_at   | datetime  | not null |  
| updated_at   | datetime  | not null |   

* index on topic_id and userable_id 

**Open Questions:**
* where do I store matches? 
* should notes be a joins table?
* clarify polymorphic associations and joins tables 