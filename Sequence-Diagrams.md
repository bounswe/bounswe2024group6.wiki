# Auth

## Create Account

## Login
```mermaid
sequenceDiagram
  actor User
  participant AuthServer
  participant Database
  User->>AuthServer: login(username, password)
  activate AuthServer
  AuthServer->>Database: Validate Credentials
  activate Database
  alt success
    Database-->>AuthServer: User Data
    AuthServer->>AuthServer: Issue JWT
    AuthServer-->>User: JWT
  else failure
    Database-->>AuthServer: failure
    deactivate Database
    AuthServer-->>User: 401 Unauthorized
    deactivate AuthServer
  end
```

# Wikidata

## Browse

## View Architect Page

## View Style Page

## View Building Page

# Feed

## View Feed

## Browse

# Post

## Create Post

## Delete Post

## Comment

## Like

## Bookmark

## Share

## Report

# Profile

## View Profile

## Update Profile

