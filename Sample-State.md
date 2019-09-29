```{
  entities: {
    patients: {
      2000: {
        id: 2000,
        nickname: 'ilovenyc',
        over_age_13: true, 
        state: 'NY',
        topics: [1, 2, 3]
        gender_pref: 'f',
        therapist_matches: [0100, 0101, 0102], 
        current_therapist: 0100, 
        chat_room: 1
      },
      2001: {
        id: 2001,
        nickname: 'betterthoughts',
        over_age_13: true, 
        state: 'NY',
        topics: [ 4, 5]
        gender_pref: 'n',
        therapist_matches: [
          0103,
          0104,
          0105
        ], 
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
        topics: [1, 2, 3],
        patient_matches: [2000, 2003],
        current_patients: [2000],
        chat_rooms: [1],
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
        topics: [4,5,6]
        patient_matches: [ 2001, 2003],
        current_patients: [ 2001, 2003],
        chat_rooms: [1, 3],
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
        sender_id: 2000,
        receiver_id: 0100
      },
      3001: {
        id: 3002,
        body: 'Thanks for sharing. Can you tell me more about how you are feeling?',
        chat_room_id: 1,
        sender_id: 0100,
        receiver_id: 2000
      }
    },

    reviews: {
      10: {
        id: 10,
        score: 5,
        title: 'Great therapist',
        body: 'Session went well I really enjoyed the messaging aspect of Talkspace. My therapist was very responsive',
        patient_id: 2000,
        therapist_id: 0101
      },
      11: {
        id: 11,
        score: 2,
        title: 'Different thoughts'
        body: 'Not sure we are a good fit for each other',
        patient_id: 2001,
        therapist_id: 0100
      }
    },
    
    topics: {
      1: {
        id: 1,
        keyword: "anxiety",
        userable_id: 2000,
        userable_type: 'patient',
      },
      1: {
        id: 1,
        keyword: "anxiety",
        userable_id: 0100,
        userable_type: 'therapist',
      },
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