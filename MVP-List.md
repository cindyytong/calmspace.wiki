# MVP List
Halcyon, a Talkspace clone, is a mental health and wellness application that removes the barriers of traditional therapy and connects patients with therapists. Patients receive a curated list of therapists they can choose from based on their preferences and patients engage with therapists through a private chat room. 

**1.Hosting on Heroku**
Complete by: 10/1/2019 (.5 day) 

**2. Patient new account creation**
Complete by: 10/3/2019 (2 day) 
* Patients can sign up, sign in, logout 
* Patients can use a demo login to try the site 
* Users cannot access any section of the site beyond the landing page and new account page without logging in 

**3. Therapist new account creation** 
Complete by: (10/4/2019 1 day) 
* Separate landing page for therapist
* Therapist can sign up, sign in, logout 
* Therapist answers qualification questions and bio info 
* Patients cannot access any section of the site that the therapist accesses  

**4. Patient answers questions on therapy goals & preferences**
Complete by 10/5/2019 (1 day) 
* User must answer each question before being able to continue 
* Questions are automatically generated upon submission of the previous 
* Questions are presented in a format that simulates a chat room
* Questions have a mix of formats including free text to clicking predefined options. 

**5. Patient is matched with therapists based on their preferences** 
Complete by:(10/7/2019 2 days)
* User receives list of three therapist matches based on answers to:
1. state (required match) 
2. gender (required match) 
3. specialties (% matching) 
* User can view bios of therapists on the match page
* User can select from these therapist to initiate a chat 

**6. User can chat with a therapist in a private chatroom**
Complete by: (10/9/2019 2 days)
* User can send messages to their selected therapist in chatroom
* User can receive messages from their therapists in chatroom

**7. Production README**
Complete by: (10/10/2019 0.5 day) 

### Open Questions:
1. Should I start by building the app out only for patients and seed it with defined therapists. If time permits add therapists as another user type? 
2. How should questions be handled? 
3. How do I make the matches between therapists and patients?
a. query all therapists with state match, if greater than 3 results, move onto b
b. query all therapists from a. with gender match, if greater than 3 results, move onto c
c. query therapists from b. with specialties matching the patient's interests, rank based on top matches and limit results to 3

### Bonus Features
1. Patients and Therapists can send voice messages in the chatroom
2. Patients and therapists receive a text notification when they have a new message 
3. User can update their profile settings and change therapist
4. Therapist can update their profile 
5. User can view resources provided on the blog 

