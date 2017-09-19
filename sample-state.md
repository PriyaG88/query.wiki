# Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "hermione_granger1",
        image_url: "http://google.com/image_of_the_worlds_largest_library"
      }
    },
   session: {
    currentUser: {
      id: 1,
      username: "hermione_granger1",
      image_url: "http://google.com/image_of_the_worlds_largest_library"
      email: "Hermione@ministryofmagic.com"
    }
   },
    questions: {
      1: {
        id: 1,
        body: "Which country has the largest convention of women leaders?",
        user_id: 1,
      }
    },
    answers: {
      1: {
        id: 1,
        body: "Hermione! It was lovely having you as a guest speaker at the world leaders convention at 
        Ilvermorny. Beauxbatons is holding their annual convention next month, it's just what you're 
        looking for!",
        user_id: 10,
        question_id: 1
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Omg, omg, the Minister of Magic is on Query, ahhhhhhhh!",
        user_id: 178,
        answer_id: 1,
      }
    },
    topics: {
      1: {
        id: 1,
        name: "Magic",
      }
    },
    errors: []
  }
}
