# React Component Hierarchy

## Root
**App**
+ `Main`
+ `NavBar`
+ `Homepage`

## Main
+ `Sign Up`
  + Choose Topics
+ `Sign In`

## NavBar
+ `Home`
+ `Answer`
+ `Search`
+ Profile Dropdown
+ `Ask Question Button`

## Homepage
+ `Feeds`
+ `QuestionIndexContainer`

## Questions
+ `QuestionIndexContainer + QuestionIndex`
  + State: `questions`, `users`
  + Components: 
    + `QuestionIndexItem`
      + State: `question_id`, `user_id`
        + `Answer`

## Answers
+ `AnswerIndexContainer` + `AnswerIndex`
  + State: `answers`, `question`
  + Components:
    + `AnswerIndexItem`
      + State: `question_id`, `user_id`
        + `Comment`

## Search
+ `SearchIndexContainer` + `SearchIndex`
  + State: `search_term`
  + Components:
    + `SearchIndexItem`


