# Auth

## Create Account
```mermaid
sequenceDiagram
  actor User
  participant AccountServer
  participant Database
  User->>AccountServer: createAccount(username, email, password)
  activate AccountServer
  activate Database
  alt success
    AccountServer->>Database: Credentials
    Database-->>AccountServer: Success
    AccountServer-->>User: <200, "Success">
  else username/email exists
    Database-->>AccountServer: <1062, ER_DUP_ENTRY>
    deactivate Database
    AccountServer-->>User: <409, "Conflict">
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
  AuthServer->>Database: Credentials
  activate Database
  alt success
    Database-->>AuthServer: <200, User Data>
    AuthServer->>AuthServer: Issue JWT
    AuthServer-->>User: <200, JWT>
  else no match
    Database-->>AuthServer: no match
    deactivate Database
    AuthServer-->>User: <401, "Unauthorized">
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
  activate WikidataClient
  WikidataClient->>Wikidata API: searchText
  activate Wikidata API
  alt success
    Wikidata API-->>WikidataClient: <200, matchList[itemID]>
    WikidataClient-->>User: <200, matchList[itemID]>
  else error
    Wikidata API-->>WikidataClient: <ERROR_CODE, ERROR_MESSAGE>
    deactivate Wikidata API
    WikidataClient-->>User: <ERROR_CODE, ERROR_MESSAGE>
    deactivate WikidataClient
  end 
```

## View Architect Page
```mermaid
sequenceDiagram
  actor User
  participant WikidataClient
  participant Wikidata API
  User->>WikidataClient: getArchitectInfo(itemID)
  activate WikidataClient
  WikidataClient->Wikidata API: getArchitectInfo(itemID)
  activate Wikidata API
  alt success
    Wikidata API-->>WikidataClient: <200, {architectProfileImageURL, buildingList[{itemID, buildingImageURL, buildingStyle, buildingCoordinates}]}>
    WikidataClient-->>User: <200, {architectProfileImageURL, buildingList[{itemID, buildingImageURL, buildingStyle, buildingCoordinates}]}>
  else error
    Wikidata API-->>WikidataClient: <ERROR_CODE, ERROR_MESSAGE>
    deactivate Wikidata API
    WikidataClient-->>User: <ERROR_CODE, ERROR_MESSAGE>
    deactivate WikidataClient
  end 
```

## View Style Page
```mermaid
sequenceDiagram
  actor User
  participant WikidataClient
  participant Wikidata API
  User->>WikidataClient: getStyleInfo(itemID)
  activate WikidataClient
  WikidataClient->Wikidata API: getStyleInfo(itemID)
  activate Wikidata API
  alt success
    Wikidata API-->>WikidataClient: <200, {relatedStyles[itemID], architects[{itemID, architectProfileImageURL}], buildingList[{itemID, buildingImageURL, buildingCoordinates}]}>
    WikidataClient-->>User: <200, {relatedStyles[itemID], architects[{itemID, architectProfileImageURL}], buildingList[{itemID, buildingImageURL, buildingCoordinates}]}>
  else error
    Wikidata API-->>WikidataClient: <ERROR_CODE, ERROR_MESSAGE>
    deactivate Wikidata API
    WikidataClient-->>User: <ERROR_CODE, ERROR_MESSAGE>
    deactivate WikidataClient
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

