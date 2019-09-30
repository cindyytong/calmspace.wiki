# Frontend Routes
* `Root`
   * `App`
      * `NavBar`
   * `MainView`
   * `Footer`

The following routes, defined in `App`, will render in `MainView`: 
* `/` 
   * `Splash` (logged out)
   * redirect to `/chatroom` when logged in as therapist or user

* `/login` (same login for therapist and user) 
   * `LoginForm`

* `/signup`
   * `SignupForm` 
   
* `/chatroom`
   * `ChatDashboard` (logged in - redirects) 
   * `ChatList` which has `ChatItem` (for therapists only) 
   * `TherapistProfile` which has `ReviewForm` (for patient only)
   * `MessageWindow` has `MessageItem` and `MessageInput`

* `/preferences` (users only) 
     * `Question`
     * `Answer`

* `/matches` (users only) 
     * `MatchList`
     * `TherapistProfile`

* `/notes` (therapists only) All chatrooms are tied to a note even if the note is empty 
     * `Note` 

# API Endpoints

## `Users`
* `GET /api/users` - returns info for NavBar and MainView 
* `POST /api/users` - sends info to backend for new patient
* `PATCH /api/users/:user_id` - update patient information 

## `Therapists` - not enabling new account creations for MVP
* `GET /api/therapists` - returns info for NavBar, MainView and profile page

### `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `ChatRooms`
* `GET /api/chatrooms/:id` - load specific chatroom 
* `POST /api/chatrooms` - create a new chatroom 

### `Messages`
* `GET /api/chatrooms/:id/messages` - load messages tied to a specific chatroom
* `GET /api/chatrooms/:id/messages/:id` - load a specific message tied to a specific chatroom
* `POST /api/chatrooms/:id/messages` - create a new message

### `Notes`
* `GET /api/therapists/:id/notes` - return all notes for specific therapist 
* `GET /api/notes/:note_id` - get a note by note id 
* `POST /api/notes` - create new note
* `PATCH /api/notes/:note_id` - edit note 
* `DELETE /api/notes/:note_id` - delete note

**Question: **
1. Can we nest under 2 wildcards as shown above for messages
2. How do I differentiate user vs therapist paths? 
3. How do I nest notes which belong to a chatroom and only therapist can see 