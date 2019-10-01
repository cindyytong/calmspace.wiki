# Calmspace Design Documents

[Heroku Link](https://calmspace.herokuapp.com/) 

Calmspace: 
* Inspiration Site: [Talkspace](https://www.talkspace.com/)
* [MVP List](https://github.com/cindyytong/halcyon/wiki/MVP-List)
* [Schema](https://github.com/cindyytong/halcyon/wiki/Schema)
* [Sample State](https://github.com/cindyytong/halcyon/wiki/Sample-State)
* [Routes](https://github.com/cindyytong/halcyon/wiki/Routes)

Open Questions:
1. Get tutorial on web hooks 
2. How should I save ids, should I differentiate ids for therapists, patients, messages, chatrooms, profiles, reviews?
3. How do I manage what a therapist can view vs. patient? Should I have separate api endpoints?  /therapists/ vs. /members
4. Talkspace is using modals for the therapist profiles and the reviews where the url is not changing, should I copy this? How will this impact front end endpoints? 
5. Can I have 2 wildcards in url i.e. see messages above 
6. Should reviews be a polymorphic association since they belong to patients and therapists?  
7. Can we nest under 2 wildcards as shown above for messages
8. How do I differentiate user vs therapist paths? 
9. How do I nest notes which belong to a chatroom and only therapist can see 