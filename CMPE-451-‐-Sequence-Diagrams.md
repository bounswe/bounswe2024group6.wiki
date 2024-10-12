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
    Database-->>AuthService: UserData
    AuthService->>TokenService: Generate JWT (userData)
    activate TokenService
    TokenService-->>AuthService: JWT
    deactivate TokenService
    AuthService-->>User: Success<JWT>
  else failure
    Database-->>AuthService: no match
    deactivate Database
    AuthService-->>User: UnauthorizedError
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
    Database-->>AuthService: TokenInvalidatedMessage
    deactivate Database
    AuthService-->>User: Success
  else JWT is invalid/expired
    AuthService-->>User: UnauthorizedError
  end
  
  deactivate AuthService
```
# Feed

## Quiz Feed
```mermaid
sequenceDiagram
  actor User
  participant QuizFeedService
  participant Database
  User->>QuizFeedService: viewQuizFeed(userId, userLevel)
  activate QuizFeedService
  QuizFeedService->>Database: FetchQuizzesByLevel(userLevel)
  activate Database
  alt quizzes found
    Database-->>QuizFeedService: QuizzesList
    QuizFeedService-->>User: DisplayQuizFeed(quizzes list)
  else no quizzes found
    Database-->>QuizFeedService: NoQuizzesFound
    deactivate Database
    QuizFeedService-->>User: DisplayEmptyFeedMessage
  end
  deactivate QuizFeedService
```

## Forum Feed
```mermaid
sequenceDiagram
  actor User
  participant ForumFeedService
  participant Database
  User->>ForumFeedService: viewForumFeed(userId)
  activate ForumFeedService
  ForumFeedService->>Database: FetchFollowedUsersPosts(userId)
  activate Database
  Database-->>ForumFeedService: FollowedUsersPosts
  deactivate Database
  ForumFeedService->>Database: FetchGeneralPosts()
  activate Database
  Database-->>ForumFeedService: GeneralPosts
  deactivate Database
  ForumFeedService->>ForumFeedService: ApplyRankingAlgorithm(followedUsersOnTop)
  ForumFeedService-->>User: DisplayForumFeed(ranked posts)
  deactivate ForumFeedService
```

# Post

## Search Post
```mermaid
sequenceDiagram
  actor User
  participant PostService
  participant Database
  participant LexvoService
  participant WordNetService
  
  User->>PostService: searchPost(userId, searchQuery)
  PostService->>Database: checkUserExists(userId)
  
  alt user exists
    Database-->>PostService: Success
    PostService->>LexvoService: fetchLexvoData(searchQuery)
    PostService->>WordNetService: fetchWordNetData(searchQuery)
    
    alt Lexvo and WordNet responses received
      LexvoService-->>PostService: lexvoData
      WordNetService-->>PostService: wordNetData
      ThreadService->>Database: queryThreads(lexvoData, wordNetData)
      
      alt relevant threads found
        Database-->>PostService: relevantPosts
        PostService-->>User: Display relevantPosts
        
      else no threads found
        Database-->>PostService: No posts found
        PostService-->>User: No relevant posts found
      end
      
    else error in semantic search
      PostService-->>User: Error in semantic search
    end
    
  else user not found
    Database-->>PostService: User Not Found
    PostService-->>User: User Not Found
  end

```
## Create Post
```mermaid
    sequenceDiagram
  actor User
  participant PostService
  participant Database
  
  User->>PostService: createPost(userId, threadTitle, threadContent)
  activate PostService
  PostService->>Database: checkUserExists(userId)
  activate Database
  
  alt user exists
    Database-->>PostService: Success
    PostService->>Database: createNewPost(userId, postTitle, postContent)
    
    alt post creation successful
      Database-->>PostService: Post Created
      PostService-->>User: Post Created
    else post creation failed
      Database-->>PostService: Error (Post Not Created)
      PostService-->>User: Post Not Created
    end
    
  else user not found
    Database-->>PostService: Error (User Not Found)
    PostService-->>User: User Not Found
  end
  deactivate Database
  deactivate PostService

```
## Delete Post

```mermaid
    sequenceDiagram
  actor User
  participant PostService
  participant Database
  
  User->>PostService: deletePost(userId, postId)
  activate PostService
  PostService->>Database: checkPostOwnership(userId, postId)
  activate Database
  
  alt post belongs to user
    Database-->>PostService: Success
    PostService->>Database: deletePost(threadId)
    
    alt deletion successful
      Database-->>PostService: Post Deleted
      PostService-->>User: Post Deleted
    else deletion failed
      Database-->>PostService: Error (Post Not Deleted)
      PostService-->>User: Post Not Deleted
    end
    
  else post does not belong to user
    Database-->>PostService: Error (Unauthorized)
    PostService-->>User: Unauthorized
  end
  deactivate Database
  deactivate PostService


```

## Add Tags To Post
```mermaid
  sequenceDiagram
  actor User
  participant PostService
  participant Database
  
  User->>PostService: addTagsToPost(userId, postId, tags)
  activate PostService
  PostService->>Database: checkPostOwnership(userId, postId)
  activate Database
  
  alt post belongs to user
    Database-->>PostService: Success
    PostService->>Database: addTags(postId, tags)
    
    alt tags added successfully
      Database-->>PostService: Tags Added
      PostService-->>User: Tags Added Successfully
    else tags addition failed
      Database-->>PostService: Error (Tags Not Added)
      PostService-->>User: Tags Not Added
    end
    
  else post does not belong to user
    Database-->>PostService: Error (Unauthorized)
    PostService-->>User: Unauthorized
  end
  deactivate Database
  deactivate PostService
```

## Remove Tags From Post
```mermaid
  sequenceDiagram
  actor User
  participant PostService
  participant Database
  
  User->>PostService: removeTagsFromPost(userId, postId, tags)
  activate PostService
  PostService->>Database: checkPostOwnership(userId, postId)
  activate Database
  
  alt post belongs to user
    Database-->>PostService: Success
    PostService->>Database: removeTags(postId, tags)
    
    alt tags removed successfully
      Database-->>PostService: Tags Removed
      PostService-->>User: Tags Removed Successfully
    else tags removal failed
      Database-->>PostService: Error (Tags Not Removed)
      PostService-->>User: Tags Not Removed
    end
    
  else post does not belong to user
    Database-->>PostService: Error (Unauthorized)
    PostService-->>User: Unauthorized
  end
  deactivate Database
  deactivate PostService
```


## Upvote/Downvote Post
```mermaid
  sequenceDiagram
  actor User
  participant PostService
  participant Database
  
  User->>PostService: votePost(userId, postId, voteType)
  activate PostService
  PostService->>Database: checkPostExists(postId)
  activate Database
  
  alt post exists
    Database-->>PostService: Success
    PostService->>Database: applyVote(userId, postId, voteType)
    
    alt vote applied successfully
      Database-->>PostService: Vote Applied
      PostService-->>User: Vote Recorded
    else vote failed
      Database-->>PostService: Error (Vote Failed)
      PostService-->>User: Vote Failed
    end
    
  else post does not exist
    Database-->>PostService: Error (Thread Not Found)
    PostService-->>User: Post Not Found
  end
  deactivate Database
  deactivate PostService
```


# Comment

## Create Comment

```mermaid
sequenceDiagram
  actor User
  participant CommentService
  participant Database
  User->> CommentService: createComment(title, content, userId)
  activate CommentService
  CommentService->>Database: StoreComment(title, content, userId)
  activate Database
  alt success
    Database-->>CommentService: Success(commentId)
    CommentService-->>User: CommentCreatedSuccess(commentId)
  else failure (e.g., database error)
    Database-->>CommentService: Failure
    deactivate Database
    CommentService-->>User: CommentCreationFailure
    deactivate CommentService
  end


```
## Delete Comment
```mermaid
sequenceDiagram
  actor User
  participant CommentService
  participant Database
  User->> CommentService: deleteComment(commentId, userId)
  activate CommentService
  CommentService->>Database: MarkAsDeleted(commentId, userId)
  activate Database
  alt success
    Database-->>CommentService: Success
    CommentService-->>User: CommentDeletedSuccess
  else failure (e.g., post not found or unauthorized)
    Database-->>CommentService: Failure
    deactivate Database
    CommentService-->>User: CommentDeletionFailure
    deactivate CommentService
  end
```

## Upvote/Downvote Comment
```mermaid
sequenceDiagram
  actor User
  participant VoteService
  participant Database
  User->>VoteService: voteComment(commentId, userId, vote)
  activate VoteService
  VoteService->>Database: CheckVotePermissions(commentId, userId)
  activate Database
  alt authorized
    Database-->>VoteService: Authorized
    VoteService->>Database: RecordVote(commentId, userId, vote)
    alt success
      Database-->>VoteService: VoteRecordedSuccess
      VoteService-->>User: VoteSuccess
    else failure (e.g., database error)
      Database-->>VoteService: VoteRecordFailure
      VoteService-->>User: VoteFailure
    end
  else unauthorized
    Database-->>VoteService: Unauthorized
    VoteService-->>User: UnauthorizedError
  end
  deactivate Database
  deactivate VoteService
```

## Bookmark Comment
?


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
```mermaid
sequenceDiagram
  actor User
  participant ProfileService
  participant Database
  User->>ProfileService: viewProfile(profileId, viewerId)
  activate ProfileService
  ProfileService->>Database: FetchProfileData(profileId)
  activate Database
  alt profile found
    Database-->>ProfileService: ProfileData(profileId + visibility settings)
    ProfileService->>ProfileService: CheckProfileVisibility(profileId, viewerId)
    alt authorized to view
      ProfileService-->>User: DisplayProfile(profile data)
    else unauthorized to view
      ProfileService-->>User: UnauthorizedError
    end
  else profile not found
    Database-->>ProfileService: ProfileNotFound
    deactivate Database
    ProfileService-->>User: ProfileNotFoundError
  end
  deactivate ProfileService
```
## Update Profile
```mermaid
sequenceDiagram
  actor User
  participant ProfileService
  participant Database
  User->>ProfileService: updateProfile(profileId, newProfileData, userId)
  activate ProfileService
  ProfileService->>Database: CheckUpdatePermissions(profileId, userId)
  activate Database
  alt authorized to update
    Database-->>ProfileService: Authorized
    ProfileService->>Database: UpdateProfileData(profileId, newProfileData)
    alt update success
      Database-->>ProfileService: UpdateSuccess
      ProfileService-->>User: ProfileUpdateSuccess
    else update failure (e.g., database error)
      Database-->>ProfileService: UpdateFailure
      ProfileService-->>User: ProfileUpdateFailure
    end
  else unauthorized
    Database-->>ProfileService: UnauthorizedError
    deactivate Database
    ProfileService-->>User: UnauthorizedError
  end
  deactivate ProfileService
```

## Follow Other Users
```mermaid
sequenceDiagram
  actor User
  participant FollowService
  participant Database
  User->>FollowService: followUser(followerId, followeeId)
  activate FollowService
  FollowService->>Database: RecordFollow(followerId, followeeId)
  activate Database
  alt follow success
    Database-->>FollowService: FollowSuccess
    FollowService-->>User: FollowSuccess
  else follow failure (e.g., database error)
    Database-->>FollowService: FollowFailure
    FollowService-->>User: FollowFailure
  end
  deactivate Database
  deactivate FollowService
```

## Unfollow Other Users
```mermaid
sequenceDiagram
  actor User
  participant FollowService
  participant Database
  User->>FollowService: unfollowUser(followerId, followeeId)
  activate FollowService
  FollowService->>Database: RemoveFollow(followerId, followeeId)
  activate Database
  alt unfollow success
    Database-->>FollowService: UnfollowSuccess
    FollowService-->>User: UnfollowSuccess
  else unfollow failure (e.g., database error)
    Database-->>FollowService: UnfollowFailure
    FollowService-->>User: UnfollowFailure
  end
  deactivate Database
  deactivate FollowService
```
