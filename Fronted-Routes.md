# Frontend Routes
* `Root`
   * `App`
      * `NavBar`
   * `MainView`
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