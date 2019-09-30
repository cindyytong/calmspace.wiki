# Halcyon Design Documents

Halcyon: 
* Inspiration Site: [Talkspace](https://www.talkspace.com/)
* [MVP List](https://github.com/cindyytong/halcyon/wiki/MVP-List)
* [Schema](https://github.com/cindyytong/halcyon/wiki/Schema)
* [Sample State](https://github.com/cindyytong/halcyon/wiki/Sample-State)
* [Routes] (https://github.com/cindyytong/halcyon/wiki/Routes)

Open Questions:
1. Get tutorial on web hooks 
2. Do I need a table for matches?
3. How should I save ids, should I differentiate ids for therapists, patients, messages, chatrooms, profiles, reviews?
4. In Schema, for polymorphic association topic do I have multiple entries for same topic id?  
5. How do I manage what a therapist can view vs. patient? Should I have separate api endpoints?  /therapists/ vs. /members
6. How do I organize list of chatrooms for a therapist who is tied to multiple chatrooms? 
7. Talkspace is using modals for the therapist profiles and the reviews where the url is not changing, should I copy this? How will this impact front end endpoints? 
8. Can I have 2 wildcards in url i.e. see messages above 
9. Should reviews be a polymorphic association since they belong to patients and therapists?  
