# Frontend Routes
* `Root`
   * `App`
      * `NavBar`
   * `MainView`
   * `Footer`

The following routes, defined in `App`, will render in `MainView`: 
* `/` 
   * `Splash` (logged out)
   * redirect to `/chatroom` when logged in as therapist or patient 

* `/login` (same login for therapist and patient) 
   * `LoginForm`

* `/signup`
   * `SignupForm` 
   
* `/chatroom`
   * `ChatDashboard` (logged in - redirects) 
   * `ChatList` which has `ChatItem` (for therapists only) 
   * `TherapistProfile` which has `ReviewForm` (for patient only)
   * `MessageWindow` has `MessageItem` and `MessageInput`

* `/preferences` (patients only) 
     * `Question`
     * `Answer`

* `/matches` (patients only) 
     * `MatchList`
     * `TherapistProfile`

* `/reviews` (therapists only) 
     * `ReviewList` which has `ReviewItem`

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

### `Reviews`
For therapists 
* `GET /api/reviews` - return all reviews 
* `GET /api/reviews/:review_id` - get a review by id 
* `GET /api/reviews/:therapist_id - get reviews for a therapist

For patients 
* `POST /api/reviews` - create new review 
* `PATCH /api/reviews/:note_id` - edit review 
* `DELETE /api/reviews/:note_id` - delete review 

