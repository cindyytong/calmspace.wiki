# Frontend Routes
* `Root`
   * `App`
      * `NavBar`
   * `MainView`
   * `Footer`

The following routes, defined in `App`, will render in `MainView`: 
* `/` 
   * `Splash` (logged out)
   * `ChatDashboard` (logged in) 
         * `ChatList` (for therapists only) 
                  * `ChatRoom`
                  * `TherapistProfile` 
            * `MessageWindow`
                * `MessageItem`
                * `MessageReply`

* `/login`
   * `LoginForm`

* `/signup`
   * `SignupForm` 

* `/preferences`
     * `Question`
     * `Answer`

* `/matches`
     * `TherapistProfile`


# API Endpoints

## `Patients`
* `GET /api/patients` - returns info for NavBar and MainView 
* `POST /api/patients` - sends info to backend for new patient
* `PATCH /api/patients/:patient_id` - update patient information 

## `Therapists`
* `GET /api/therapists` - returns info for NavBar, MainView and profile page
* `POST /api/therapists` - sends info to backend for new patient
* `PATCH /api/therapists/:therapist_id` - update patient information 

### `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `ChatRooms`
* `GET /api/chatroom/:id` - load specific chatroom 
* `POST /api/chatroom/:id` - create a new chatroom 

### `Messages`
* `GET /api/chatroom/:id/messages` - load messages tied to a specific chatroom
* `GET /api/chatroom/:id/messages/:id` - load a specific message tied to a specific chatroom
* `POST /api/messages` - create a new message

### `Notes`
* `GET /api/notes` - return all notes 
* `GET /api/notes/:note_id` - get a note by id 
* `GET /api/notes/:therapist_id - get notes for a therapist
* `POST /api/notes` - create new note
* `PATCH /api/notes/:note_id` - edit note 
* `DELETE /api/notes/:note_id` - delete note

Questions:
1. How do I organize list of chatrooms for a therapist who is tied to multiple? 
2. Can I have 2 wildcards in url i.e. see messages above  
3. How should I nest notes - return by therapist or by chatroom? Same with messages 