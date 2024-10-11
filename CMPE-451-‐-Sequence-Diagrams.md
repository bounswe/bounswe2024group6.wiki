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

## Create Thread
```mermaid
  sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: createThread(userID, threadHeader, threadBody)
  activate ThreadService
  ThreadService->>Database: Credentials
  activate Database
  
  alt success
    Database-->>ThreadService: Success
    ThreadService-->>User: Success
  else username/email exists
    Database-->>ThreadService: Failure
    deactivate Database
    ThreadService-->>User: Failure
  end
  deactivate ThreadService

```
## Delete Thread

```mermaid
  sequenceDiagram
  actor User
  participant ThreadService
  participant Database
  
  User->>ThreadService: deleteThread(userID, threadId)
  activate ThreadService
  ThreadService->>Database: Credentials
  activate Database
  
  alt success
    Database-->>ThreadService: Success
    ThreadService-->>User: Success
  else username/email exists
    Database-->>ThreadService: Failure
    deactivate Database
    ThreadService-->>User: Failure
  end
  deactivate ThreadService

```

## Add Tags To Thread

## Remove Tags To Thread

## Upvote/Downvote Thread

# Post

## Search Post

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

## Solve Quiz

## Delete Quiz (Only Admin)

## Add a Quiz to the Favourites

## Remove a Quiz from the Favourites

## Search Quizzes

## Add a Difficulty Level Tag to a Quiz 

# Profile

## View Profile

## Update Profile

## Follow Other Users

## Unfollow Other Users
