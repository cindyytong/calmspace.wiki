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
| created_at      | datetime  | not null                                   |  
| updated_at      | datetime  | not null                                   |  

index users on:
* email
* username
* session_token
* password_digest 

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

### ```chat_rooms```
| column name  | data type | details  | 
|--------------|-----------|----------|
| id           | integer   | not null | 
| user_id    | integer   | not null, foreign key |
| therapist_id | integer   | not null, foreign key |  
| note_id | integer   | foreign keys | 
| created_at   | datetime  | not null | 
| updated_at   | datetime  | not null |

* note_id belongs to a therapist

### ```messages``` Polymorphic Association
| column name  | data type | details                         | 
|--------------|-----------|---------------------------------|
| id           | integer   | null: false, primary key           |
| body         | string    | null: false, minimum length 1      |
| chat_room_id | integer   | null: false, foreign key  | 
| messageable_id    | integer   | null: false, foreign key  |
| messageable_type    | string   | null: false, user/ therapist  |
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
| body     | text  | | 
| created_at   | datetime  | not null |
| updated_at   | datetime  | not null |

# Joins Tables 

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
