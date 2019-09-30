```{
  entities: {
    patients: {
      2000: {
        id: 2000,
        nickname: 'ilovenyc',
        over_age_13: true, 
        state: 'NY',
        topic_ids: [1, 2, 3]
        gender_pref: 'f',
        current_therapist: 0100, 
        chat_room: 1
      },
      2001: {
        id: 2001,
        nickname: 'betterthoughts',
        over_age_13: true, 
        state: 'NY',
        topic_ids: [ 4, 5]
        gender_pref: 'n', 
        current_therapist: 0103, 
        chat_room: 2
      }
    },

    therapists: {
      0100: {
        id: 0100,
        first_name: 'Sally',
        last_name: 'Smith',
        licensed_state: 'NY',
        bio: 'We believe in real, practical Transformative Psychotherapy focusing on more than just symptoms, helping each client live his/her happiest life through Positive Psychology. We use Mindfulness Techniques to help understand your thoughts and feelings and how these manifest in your body: yesterday, today and projecting into the future.',
        degree: 'LCAT',
        gender: 'f',
        img_url: '/profilepic.img',
        topic_ids: [1, 2, 3],
        user_ids: [2000],
        chat_room_ids: [1],
      },
      0101: {
        id: 0101, 
        first_name: 'Ben',
        last_name: 'Wishaw',
        licensed_state: 'NY',
        bio: 'We believe in real, practical Transformative Psychotherapy focusing on more than just symptoms, helping each client live his/her happiest life through Positive Psychology. We use Mindfulness Techniques to help understand your thoughts and feelings and how these manifest in your body: yesterday, today and projecting into the future.',
        degree: 'LCAT',
        gender: 'f',
        img_url: '/profilepic2.img',
        topic_ids: [4,5,6]
        user_ids: [ 2001, 2003],
        chat_room_ids: [1, 3],
      }
    },

    chat_rooms: {
      1: {
        id: 1,
        patient_id: 2000 ,
        therapist_id: 0100,
        message_ids: [3000, 3001, 3002, 3003, 3008, 3009 ],
        note_id: 11
      },
      2: {
        id: 2,
        patient_id: 2001 ,
        therapist_id: 0101,
        message_ids: [3008, 3009, 3000, 3001, 3002, 3003 ],
        note_id: 10
      }
    }, 

    messages: {
      3000: {
        id: 3001,
        body: 'I've been feeling very anxious lately.',
        chat_room_id: 1,
        author_id: 2000
      },
      3001: {
        id: 3002,
        body: 'Thanks for sharing. Can you tell me more about how you are feeling?',
        chat_room_id: 1,
        author_id: 0100
      }
    },
    
    topics: {
      1: {
        id: 1,
        topics: "anxiety"
      },
      2: {
        id: 2,
        topic: "depression"
      },
    }
  },

  notes: {
      10: {
        id: 10,
        body: 'Session went well it seems like she may be stressed out .....',
        chat_room_id: 2
      },
      11: {
        id: 11,
        body: 'Thanks for sharing. Can you tell me more about how you are feeling?',
        chat_room_id: 1
      }
    },

  ui: {
        loading: false,
  },

    errors: {
        login: ['Incorrect username & password combination'],
        signup: ['Password too short. Must be at least six characters', 'Username taken', 'An account already exists for this email']
        message: ['message body cannot be blank'],
  },
    session: {
        currentUser: null
  }
}```