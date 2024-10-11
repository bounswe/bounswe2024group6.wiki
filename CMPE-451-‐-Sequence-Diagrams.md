# Auth

## Create Account
```mermaid
sequenceDiagram
  actor User
  participant RegistrationService
  participant Database
  User->> RegistrationService: createAccount(username, email, password, user_level)
  activate RegistrationService
  RegistrationService->>Database: Credentials
  activate Database
  alt success
    Database-->>RegistrationService: Success
    RegistrationService-->>User: Success
  else username/email exists
    Database-->>RegistrationService: Failure
    deactivate Database
    RegistrationService-->>User: Failure
    deactivate RegistrationService
  end
```
## Login
```mermaid
sequenceDiagram
  actor User
  participant AuthService
  participant Database
  User->>AuthService: login(username, password)
  activate AuthService
  AuthService->>Database: Verify Credentials
  activate Database
  
  alt success
    Database-->>AuthService: <200, userData>
    AuthService->>TokenService: Generate JWT (userData)
    activate TokenService
    TokenService-->>AuthService: JWT
    deactivate TokenService
    AuthService-->>User: <200, JWT>
  else failure
    Database-->>AuthService: no match
    deactivate Database
    AuthService-->>User: <401, "Unauthorized">
  end
  
  deactivate AuthService
```

## Logout
```mermaid
sequenceDiagram
  actor User
  participant AuthService
  participant Database
  User->>AuthService: logout(JWT)
  activate AuthService
  
  alt JWT is valid
    AuthService->>Database: Invalidate Token
    activate Database
    Database-->>AuthService: <200, Token invalidated>
    deactivate Database
    AuthService-->>User: <200, "Logged out">
  else JWT is invalid/expired
    AuthService-->>User: <401, "Unauthorized">
  end
  
  deactivate AuthService
```
# Feed

## View Feed

# Thread (Forum)

## Search Thread
```mermaid
sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  participant LexvoService
  participant WordNetService
  
  User->>ThreadService: searchThread(userId, searchQuery)
  ThreadService->>Database: checkUserExists(userId)
  
  alt user exists
    Database-->>ThreadService: Success
    ThreadService->>LexvoService: fetchLexvoData(searchQuery)
    ThreadService->>WordNetService: fetchWordNetData(searchQuery)
    
    alt Lexvo and WordNet responses received
      LexvoService-->>ThreadService: lexvoData
      WordNetService-->>ThreadService: wordNetData
      ThreadService->>Database: queryThreads(lexvoData, wordNetData)
      
      alt relevant threads found
        Database-->>ThreadService: relevantThreads
        ThreadService-->>User: Display relevantThreads
        
      else no threads found
        Database-->>ThreadService: No threads found
        ThreadService-->>User: No relevant threads found
      end
      
    else error in semantic search
      ThreadService-->>User: Error in semantic search
    end
    
  else user not found
    Database-->>ThreadService: User Not Found
    ThreadService-->>User: User Not Found
  end

```
## Create Thread
```mermaid
    sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: createThread(userId, threadTitle, threadContent)
  activate ThreadService
  ThreadService->>Database: checkUserExists(userId)
  activate Database
  
  alt user exists
    Database-->>ThreadService: Success
    ThreadService->>Database: createNewThread(userId, threadTitle, threadContent)
    
    alt thread creation successful
      Database-->>ThreadService: Thread Created
      ThreadService-->>User: Thread Created
    else thread creation failed
      Database-->>ThreadService: Error (Thread Not Created)
      ThreadService-->>User: Thread Not Created
    end
    
  else user not found
    Database-->>ThreadService: Error (User Not Found)
    ThreadService-->>User: User Not Found
  end
  deactivate Database
  deactivate ThreadService

```
## Delete Thread

```mermaid
    sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: deleteThread(userId, threadId)
  activate ThreadService
  ThreadService->>Database: checkThreadOwnership(userId, threadId)
  activate Database
  
  alt thread belongs to user
    Database-->>ThreadService: Success
    ThreadService->>Database: deleteThread(threadId)
    
    alt deletion successful
      Database-->>ThreadService: Thread Deleted
      ThreadService-->>User: Thread Deleted
    else deletion failed
      Database-->>ThreadService: Error (Thread Not Deleted)
      ThreadService-->>User: Thread Not Deleted
    end
    
  else thread does not belong to user
    Database-->>ThreadService: Error (Unauthorized)
    ThreadService-->>User: Unauthorized
  end
  deactivate Database
  deactivate ThreadService


```

## Add Tags To Thread
```mermaid
  sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: addTagsToThread(userId, threadId, tags)
  activate ThreadService
  ThreadService->>Database: checkThreadOwnership(userId, threadId)
  activate Database
  
  alt thread belongs to user
    Database-->>ThreadService: Success
    ThreadService->>Database: addTags(threadId, tags)
    
    alt tags added successfully
      Database-->>ThreadService: Tags Added
      ThreadService-->>User: Tags Added Successfully
    else tags addition failed
      Database-->>ThreadService: Error (Tags Not Added)
      ThreadService-->>User: Tags Not Added
    end
    
  else thread does not belong to user
    Database-->>ThreadService: Error (Unauthorized)
    ThreadService-->>User: Unauthorized
  end
  deactivate Database
  deactivate ThreadService
```

## Remove Tags To Thread
```mermaid
  sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: removeTagsFromThread(userId, threadId, tags)
  activate ThreadService
  ThreadService->>Database: checkThreadOwnership(userId, threadId)
  activate Database
  
  alt thread belongs to user
    Database-->>ThreadService: Success
    ThreadService->>Database: removeTags(threadId, tags)
    
    alt tags removed successfully
      Database-->>ThreadService: Tags Removed
      ThreadService-->>User: Tags Removed Successfully
    else tags removal failed
      Database-->>ThreadService: Error (Tags Not Removed)
      ThreadService-->>User: Tags Not Removed
    end
    
  else thread does not belong to user
    Database-->>ThreadService: Error (Unauthorized)
    ThreadService-->>User: Unauthorized
  end
  deactivate Database
  deactivate ThreadService
```


## Upvote/Downvote Thread
```mermaid
  sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: voteThread(userId, threadId, voteType)
  activate ThreadService
  ThreadService->>Database: checkThreadExists(threadId)
  activate Database
  
  alt thread exists
    Database-->>ThreadService: Success
    ThreadService->>Database: applyVote(userId, threadId, voteType)
    
    alt vote applied successfully
      Database-->>ThreadService: Vote Applied
      ThreadService-->>User: Vote Recorded
    else vote failed
      Database-->>ThreadService: Error (Vote Failed)
      ThreadService-->>User: Vote Failed
    end
    
  else thread does not exist
    Database-->>ThreadService: Error (Thread Not Found)
    ThreadService-->>User: Thread Not Found
  end
  deactivate Database
  deactivate ThreadService
```


# Post

## Search Post
```mermaid
sequenceDiagram
  actor User
  participant PostService
  participant Database
  User->>PostService: searchPost(searchQuery, userId)
  activate PostService
  PostService->>Database: FetchPostsAndPermissionData(searchQuery)
  activate Database
  alt posts found
    Database-->>PostService: FoundPostsWithPermissionData(list of posts + metadata)
    PostService->>PostService: CheckPermissions(list of posts, userId)
    alt posts visible
      PostService-->>User: DisplayFoundPosts(filtered list)
    else no posts visible
      PostService-->>User: NoPostsVisible
    end
  else no posts found
    Database-->>PostService: NoPostsFound
    deactivate Database
    PostService-->>User: NoPostsFound
  end
  deactivate PostService
```


## Create Post

```mermaid
sequenceDiagram
  actor User
  participant PostService
  participant Database
  User->> PostService: createPost(title, content, userId)
  activate PostService
  PostService->>Database: StorePost(title, content, userId)
  activate Database
  alt success
    Database-->>PostService: Success(postId)
    PostService-->>User: PostCreatedSuccess(postId)
  else failure (e.g., database error)
    Database-->>PostService: Failure
    deactivate Database
    PostService-->>User: PostCreationFailure
    deactivate PostService
  end


```
## Delete Post
```mermaid
sequenceDiagram
  actor User
  participant PostService
  participant Database
  User->> PostService: deletePost(postId, userId)
  activate PostService
  PostService->>Database: MarkAsDeleted(postId, userId)
  activate Database
  alt success
    Database-->>PostService: Success
    PostService-->>User: PostDeletedSuccess
  else failure (e.g., post not found or unauthorized)
    Database-->>PostService: Failure
    deactivate Database
    PostService-->>User: PostDeletionFailure
    deactivate PostService
  end
```

## Upvote/Downvote Post

## Bookmark Post


# Quizzes

## Create Quiz
```mermaid
sequenceDiagram
  actor User
  participant QuizService
  participant Database
  participant LexvoService
  
  User->>QuizService: createQuiz(userId, quizTitle, questionType)
  QuizService->>Database: checkUserPermissions(userId)
  
  alt user has permissions
    Database-->>QuizService: Success
    QuizService->>LexvoService: fetchAnswerOptions(questionType, question)
    LexvoService-->>QuizService: answerOptions
    QuizService->>Database: addQuestionToQuiz(userId, quizTitle, answerOptions)
    Database-->>QuizService: Question Added
    QuizService-->>User: Quiz Created Successfully
    
  else user lacks permissions
    Database-->>QuizService: Permission Denied
    QuizService-->>User: Permission Denied
  end

```

## Solve Quiz
```mermaid
sequenceDiagram
  actor User
  participant QuizService
  participant Database
  
  User->>QuizService: solveQuiz(userId, quizId, answers)
  QuizService->>Database: getQuiz(quizId)
  
  alt quiz exists
    Database-->>QuizService: quizData
    QuizService->>QuizService: validateAnswers(quizData, answers)
    
    QuizService->>QuizService: calculateScore(quizData, answers)
    QuizService-->>QuizService: score
    
    alt answers are sufficient to pass
      QuizService->>Database: saveQuizResult(userId, quizId, score)
      Database-->>QuizService: Result Saved
      QuizService-->>User: Quiz Passed with score
      
    else answers are insufficient to pass
      QuizService->>Database: saveQuizResult(userId, quizId, score)
      Database-->>QuizService: Result Saved
      QuizService-->>User: Quiz Failed with score
    end
    
  else quiz does not exist
    Database-->>QuizService: Quiz Not Found
    QuizService-->>User: Quiz Not Found
  end

```

## Delete Quiz (Only Admin)
```mermaid
sequenceDiagram
  actor Admin
  participant QuizService
  participant Database
  
  Admin->>QuizService: deleteQuiz(adminId, quizId)
  QuizService->>Database: checkAdminPermissions(adminId)
  
  alt admin has permissions
    Database-->>QuizService: Success
    QuizService->>Database: deleteQuiz(quizId)
    Database-->>QuizService: Quiz Deleted
    QuizService-->>Admin: Quiz Deleted Successfully
    
  else admin lacks permissions
    Database-->>QuizService: Permission Denied
    QuizService-->>Admin: Permission Denied
  end
```
## Add a Quiz to the Favourites
```mermaid
sequenceDiagram
  actor User
  participant QuizService
  participant Database
  
  User->>QuizService: addQuizToFavourites(userId, quizId)
  QuizService->>Database: checkIfQuizExists(quizId)
  
  alt quiz exists
    Database-->>QuizService: Quiz Found
    QuizService->>Database: addQuizToFavourites(userId, quizId)
    Database-->>QuizService: Quiz Added to Favourites
    QuizService-->>User: Quiz Added to Favourites Successfully
    
  else quiz does not exist
    Database-->>QuizService: Quiz Not Found
    QuizService-->>User: Quiz Not Found
  end

```
## Remove a Quiz from the Favourites
```mermaid
sequenceDiagram
  actor User
  participant QuizService
  participant Database
  
  User->>QuizService: removeQuizFromFavourites(userId, quizId)
  QuizService->>Database: checkIfFavouriteQuizExists(userId, quizId)
  
  alt quiz is in favourites
    Database-->>QuizService: Quiz Found in Favourites
    QuizService->>Database: removeQuizFromFavourites(userId, quizId)
    Database-->>QuizService: Quiz Removed from Favourites
    QuizService-->>User: Quiz Removed from Favourites Successfully
    
  else quiz is not in favourites
    Database-->>QuizService: Quiz Not Found in Favourites
    QuizService-->>User: Quiz Not in Favourites
  end

```
## Search Quizzes
```mermaid
sequenceDiagram
  actor User
  participant QuizService
  participant Database
  
  User->>QuizService: searchQuizzes(userId, searchCriteria)
  QuizService->>Database: fetchQuizzes(searchCriteria)
  
  alt quizzes found
    Database-->>QuizService: quizList
    QuizService-->>User: quizList
    
  else no quizzes found
    Database-->>QuizService: No Quizzes Found
    QuizService-->>User: No Quizzes Found
  end
```

## Bookmark Quiz
```mermaid
sequenceDiagram
  actor User
  participant QuizService
  participant Database
  
  User->>QuizService: bookmarkQuiz(userId, quizId)
  QuizService->>Database: checkIfQuizExists(quizId)
  
  alt quiz exists
    Database-->>QuizService: Quiz Found
    QuizService->>Database: bookmarkQuiz(userId, quizId)
    Database-->>QuizService: Quiz Added to Favourites
    QuizService-->>User: Quiz Added to Favourites Successfully
    
  else quiz does not exist
    Database-->>QuizService: Quiz Not Found
    QuizService-->>User: Quiz Not Found
  end
```
# Profile

## View Profile

## Update Profile

## Follow Other Users

## Unfollow Other Users
