# Auth

## Create Account
```mermaid
sequenceDiagram
  actor User
  participant AccountServer
  participant Database
  User->>AccountServer: createAccount(username, email, password)
  activate AccountServer
  AccountServer->>Database: Credentials
  activate Database
  alt success
    Database-->>AccountServer: Success
    AccountServer-->>User: Success
  else username exists
    Database-->>AccountServer: Username Already Exists
    AccountServer-->>User: 409 Conflict (Username Already Exists)
  else email exists
    Database-->>AccountServer: Email Already Exists
    deactivate Database
    AccountServer-->>User: 409 Conflict (Email Already Exists)
    deactivate AccountServer
  end
```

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
```mermaid
sequenceDiagram
  actor User
  participant WikidataClient
  participant Wikidata API
  User->>WikidataClient: browse(searchText)
  WikidataClient->>Wikidata API: searchText
  alt success
    Wikidata API-->>WikidataClient: <200, matchList[itemID]>
    WikidataClient-->>User: <200, matchList[itemID]>
  else failure
    Wikidata API-->>WikidataClient: <ERROR_CODE, ERROR_MESSAGE>
    WikidataClient-->>User: <ERROR_CODE, ERROR_MESSAGE>
  end 
```

## View Architect Page
```mermaid
sequenceDiagram
  actor User
  participant WikidataClient
  participant Wikidata API
  User->>WikidataClient: browse(searchText)
  WikidataClient->>Wikidata API: searchText
  alt success
    Wikidata API-->>WikidataClient: matchList
    WikidataClient-->>User: matchList
  else failure
    Wikidata API-->>WikidataClient: error code
    WikidataClient-->>User: error code
  end 
```

## View Style Page
```mermaid
sequenceDiagram
  actor User
  participant WikidataClient
  participant Wikidata API
  User->>WikidataClient: browse(searchText)
  WikidataClient->>Wikidata API: searchText
  alt success
    Wikidata API-->>WikidataClient: matchList
    WikidataClient-->>User: matchList
  else failure
    Wikidata API-->>WikidataClient: error code
    WikidataClient-->>User: error code
  end 
```

## View Building Page
```mermaid
sequenceDiagram
  actor User
  participant WikidataClient
  participant Wikidata API
  User->>WikidataClient: browse(searchText)
  WikidataClient->>Wikidata API: searchText
  alt success
    Wikidata API-->>WikidataClient: matchList
    WikidataClient-->>User: matchList
  else failure
    Wikidata API-->>WikidataClient: error code
    WikidataClient-->>User: error code
  end 
```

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

