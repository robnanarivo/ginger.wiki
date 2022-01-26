# ER Diagram and NoSQL Schema Design
## ER Diagram
<img src="https://github.com/cis557/fall-2021-project-group-centric-social-network-team-15/wiki/ERDiagram.png"/>

## NoSQL Schema Design
We use NoSQL MongoDB as our database. Most of our data is in video, image, audio forms that does not have a formal schema. In addition, our social group app has less requirement on the consistency of our data. The cheap cost and ease of parallelism of NoSQL DB is also a big bonus.
### User Schema
```
  User:
    type: object
    required:
    - email
    - userName
    - password
    properties:
      userId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      email:
        type: string
        example: nobody@upenn.edu
      userName:
        type: string
        example: super_noob
      password:
        type: string
        example: password123
      profilePicture:
        type: string
      flags:
        type: array
        items: postId
      hides:
        type: array
        items: postId
      isActive:
        type: boolean
      registrationDate:
        type: string
        format: date-time
        example: 2017-07-21T17:32:28Z
```
### Content Schema
```
  Content:
    type: object
    properties:
      text:
        type: string
        example: text content
      image:
        type: string
      audio:
        type: string
      video:
        type: string
```
### Post Schema
``` 
  Post:
    type: object
    required:
    - groupId
    - userId
    - content
    properties:
      postId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      groupId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      creatorId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      title:
        type: string
        example: my title
      content: contentId
      timeStamp:
        type: string
        format: date-time
        example: 2017-07-21T17:32:28Z
      comments:
        type: array
        items: commentId
      flagedBy:
        type: array
        items: userId
     hiddenBy:
        type: array
        items: userId
```
### Comment Schema
```
  Comment:
    type: object
    required:
    - commentId
    - userId
    - content
    - timeStamp
    - parentPostId
    properties:
      commentId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      userId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      content:
        type: string
        example: somewhat random text
      timeStamp:
        type: string
        format: date-time
        example: 2017-07-21T17:32:28Z
      parentPostId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
```
### Group Schema
```
  Group:
    type: object
    required:
    - groupId
    - groupName
    - users
    - posts
    - topics
    - groupType
    - creator
    - timestamp
    properties:
      groupId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      groupName:
        type: string
        example: PennSEAS
      groupType:
        type: string
        example: public
      users:
        type: array
        items: userId
      posts:
        type: array
        items: postId
      topics:
        type: array
        items:
          type: string
      creator: userId
      timeStamp:
        type: string
        format: date-time
        example: 2017-07-21T17:32:28Z
      memberNum:
        type: integer
        example: 114514
      admins:
        type: array
        items: userId
      applicantIds:
        type: array
        items: userId
```
### Message Schema
```
  Message:
    type: object
    required:
    - id
    - sender
    - recipient
    - content
    - timestamp
    properties:
      id:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      sender: userId
      recipient: userId
      message:
        type: object
        properties:
          contentType:
            type: string
            example: image/png
          content:
            type: string
            example: message text or media name in GridFS
      timeStamp:
        type: string
        format: date-time
        example: 2017-07-21T17:32:28Z
```
### Notification Schema
```
  Notification:
    type: object
    required:
    - notificationId
    - type
    - recipient
    - content
    properties:
      notificationId:
        type: string
        format: uuid
        example: d290f1ee-6c54-4b01-90e6-d701748f0851
      type:
        type: string
        example: APPLY || MENTION || GENERAL
      recipient: userId
      params:
        type: object
      content:
        type: string
      hasRead:
        type: boolean
```