# Auth

## Create Account
```mermaid
sequenceDiagram
  actor User
  participant RegistrationService
  participant Database
  User->> RegistrationService: createAccount(username, email, password, user_level)
  activate RegistrationService
  activate Database
  alt success
    RegistrationService->>Database: Credentials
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

## Logout

# Feed

## View Feed

# Post (Forum)

## Search Post

## Create Post

## Delete Post

## Comment

## Bookmark

## Report

## Add tags to a post 

## Remove tags from a post 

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
