# Front-End

The following is a screenshot taken of the landing page for an _non-authenticated_ user for the **Decider** application.

![image](https://github.com/jamestkelly/decider/assets/68367226/c540d76e-4fd8-453f-ac7e-a87e1a72426c)

The application has predominantly designed from GUI perspective via [Figma](https://www.figma.com/file/G71lWR7qZvZgSm7m8tTre4/Decider-v1?node-id=0%3A1&t=RjmxLgjzyk9ZGLXA-1). 

# Back-End

This section denotes the basic overview of the `back-end` architecture design for the **Decider** application. 

## Basic Class Diagram

```mermaid
classDiagram
    Server <|-- Channel
    Server <|-- User
    Channel <|-- Item
    Item <|-- Vote
    Item <|-- Comment
    Comment <|-- Vote
    Server : +int numUsers
    Server : +String name
    Server : +Channel[] channels
    Server : -String owner
    Server : -String[] adminIDs
    Server : -String[] userIDs
    Server: +addUser()
    Server: +removeUser()
    Server: +addAdmin()
    Server: +removeAdmin()
    Server: +changeOwner()
    Server: +addChannel()
    Server: +removeChannel()
    Server: +editName()
    class Channel {
        +String ID
        +String name
        +String type
        +String[] itemIDs
        +editChannel()
        +addItemById()
        +editItemById()
        +deleteItemById()
    }
    class Item {
        +String id
        +String type
        -User user
        -String title
        -String body
        -String[] media = []
        -Comment[] comments = []
        -Vote[] votes = []
        +addVote()
        +editVote()
        +removeVote()
        -calculateVotes()
        +addComment()
        +editComment()
        +removeComment()
    }
    class Vote {
        +String userId
        +boolean vote
        +Date timeStamp
    }
    class Comment {
        +String userId
        +String body
        +Date timestamp
        +Vote[] votes = []
    }
    class User {
        +String name
        +String id
        +String email
        +String avatarUrl
        -String password
        -String[] serverIds
        +editName()
        +editEmail()
        +editAvatar()
        +editPassword()
        +joinServer()
        +leaveServer()
    }
```

## Data Storage

The following example snippet is of how a server in its most basic form could be stored in the Firebase Realtime Database.

```json
{
  "servers": {
    "decider": {
      "name": "Decider",
      "channels": [
        {
          "name": "General",
          "Items": [
            ...
          ]
        }
      ]
    }
  }
}
```