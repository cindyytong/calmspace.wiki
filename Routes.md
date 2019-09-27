# Frontend Routes
* `Root`
   * `App`
      * `NavBar`
   * `MainView`
      * `Preferences`
         * `Question`
         * `Answer`
      * `Matches`
         * `TherapistProfile`
      * `ChatDashboard`
         * `ChatList` (for therapists) 
         * `ChatRoom`
            * `TherapistProfile` 
            * `MessageWindow`
                * `MessageItem`
                * `MessageReply`
   * `Footer`

* `/`
   * Splash (logged out new user) 
   * SessionForm (logged out existing user => redirect to /login) 
   * MainView (logged in) 

* `/login`
   * SessionForm

* `/signup`
   * SessionForm 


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

Questions:
1. How do I organize list of chatrooms for a therapist who is tied to multiple? 
2. Can I have 2 wildcards in url i.e. see messages above  