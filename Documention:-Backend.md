###  Backend APIs List
 

 **1. Get Post API**

This API is get all the posts present in the database along with tags present in each post.

    GET /post

 
 #### Example Request:

    GET  /post

Responses contains all the posts in the database.

#### Example Response:

    {
       "Posts":[
          {
             "PostsUId":1,
             "Type":"Blog",
             "Title":"Go",
             "Summary":"GoLang",
             "Content":"Content",
             "Linked_Post":0,
             "Status":"Draft",
             "CreatedAt":"2022-02-04T13:24:29.270929-05:00",
             "UpdatedAt":"2022-02-04T13:24:29.270929-05:00",
             "TagList":[
                "Frontend",
                "Backend",
                "Database"
             ]
          }
       ]
    }
#### Status Codes:

 1.   **200**: No error
 2.   **500**: Internal Server Error



 **2. Delete Post  API**

This API is used to delete any post that user don't want it in his dashboard.

 #### Example Request:

     DELETE /deleteposts/{id}

id is the post's unique id that user wants to be deleted.

#### Example Request:


     DELETE /deleteposts/2

#### Example Response:

    {
	    result: "Successfully Deleted"
    }

#### Status Codes:

-   **200**: No error
-   **500**: Internal Server Error


#### 3. Create new Post API
This API creates a new Post

    POST  /post

#### Example Request:

    {	
        "Type": "Blockchain", 
        "Title": "Trade on Margin with 0% Interest",
        "Summary": "Get up to 5x leverage with 0% interest ",
        "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
        "Linked_Post": 0,
        "Status": "Draft",
        "Tags": "Crypto,Bitcoin"
    }

#### Example Responses:

    {
        "result": "Created"
    }


#### Status Codes:

-   **200**: No error
-   **500**: Internal Server Error


#### 4. TopTags API
This API is used to display top tags to user

    GET  /topTags

#### Example Responses:

    {
    "TagList":["Backend","S3","Amazon Web Service","Frontend","Distributed Systems","Golang","EC2","Crypto","BlockChain","Finance","United States","Database"]
    }

#### Status Codes:

-   **200**: No error
-   **500**: Internal Server Error

#### 5. Edit existing Post API
This API updates the contents of an existing Post.
Note: Tags linked with the post cannot be edited.

    PUT  /post/{POST_ID}

#### Example Request Body:

    {	
        "Type": "Blockchain", 
        "Title": "Trade on Margin with 0% Interest",
        "Summary": "Get up to 5x leverage with 0% interest ",
        "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
        "Linked_Post": 0,
        "Status": "Post",
    }

#### Example Responses:

    {
        "result": "OK"
    }


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable 


#### 6. Get single Post API
This API returns the contents of a single Post based on the Post_ID.

    GET  /post/{POST_ID}

#### Example Response Body:

    {	
    "PostsUId": 5,
    "Type": "Post",
    "Title": "Golang structs",
    "Summary": "How to marshal a struct field that doesn’t implement the Marshaler interface",
    "Content": "We needed to marshal a Go struct to JSON and BSON (binary JSON, a serialization format developed by MongoDB), but one of the fields in my struct was an interface that needed special handling.",
    "Linked_Post": 1,
    "Status": "Draft",
    "CreatedAt": "0001-01-01T00:00:00Z",
    "UpdatedAt": "2022-02-27T17:01:32.29849-05:00",
    "TagList": null,
    "Tags": "Golang,Tech"
    }

#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable 


#### 7. Get Top 10 Tags API
This API is used to display top 10 tags to the user.

    GET  /topTags

#### Example Responses:

      {
        "TagList": [
            "Backend",
            "S3",
            "Amazon Web Service",
            "Frontend",
            "Distributed Systems",
            "Golang",
            "EC2",
            "Crypto",
            "BlockChain",
            "Finance",
            "United States",
            "Database"
        ]
    }

#### Status Codes:

-   **200**: No error
-   **500**: Internal Server Error

#### 8. Login User API

This API is used for user login.

```
PUT  /login
```

#####  Example Request Body:

```
{
    "Emailid":"test@test.com",
    "Password":"pass"
}
```

##### Example Responses:

```
{
    "Access_Token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InMucGFyaWtoQHVmbC5lZHUiLCJVc2VyaWQiOjIsImV4cCI6MTY0ODgzODE2MH0.N6KzeI3T5pfJycYpdoTlr_Dr4jpKYbiXK-Z_64BYFec",
    "Email": "test@test.com",
    "Result": "Successfully logged in.",
    "UserName": "test"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 9. Follow User API

This API allows user to follow other users and this foolowed user are linked with current users.

```
GET  /follow/{userid}
```
##### Header:

    Authorization: Access token
##### Example Response Body:

```
{	
    "result": "Created"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

####  10. Get UnFollow API

This API is used to unfollow a user that current user wants to remove connection with followed user.

```
GET  /unfollow/{userid}
```
##### Header:

    Authorization: Access token
##### Example Responses:

```
{	
    "result": "Created"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

####  11. Get UserList API

This API is used to get list of all users except the current user. As this list is used by user to foolow or unfollow other user's.

```
GET  /userlist
```
##### Header:

    Authorization: Access token
##### Example Responses:

```
{
    "Users": [
        {
        "UserId": 1,
        "Username": "test",
        "About": "about test",
        "Follow": 0
        }
    ]
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

####  12. Get User's Own Post API

This API is used to show all post created by the user.

```
GET  /post
```


##### Header:

    Authorization: Access token

##### Example Response:

```
{
    "Posts": [
        {
        "PostsUId": 2,
        "Type": "Blockchain kj",
        "Title": "Trade on Margin with 0% Interest jnkdv dcsac cjhdsbv",
        "Summary": "Get up to 5x leverage with 0% interest ",
        "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade  with up to 5x leverage.",
        "Linked_Post": 0,
        "Status": "Draft",
        "CreatedAt": "2022-03-30T17:55:08.115856-04:00",
        "UpdatedAt": "2022-03-30T17:55:08.115856-04:00",
        "TagList": [
            "crypto",
            "bitcoin"
            ],
        "Tags": "Crypto,Bitcoin"
        }
    ]
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

####  13. Get SearchPost  API

This API is used to get all the post searched by user.

```
POST /search
```
#####  Example Request Body:

```
{
    "Text": "movie"
}
```

##### Header:

    Authorization: Access token
##### Example Responses:

```
{
    "Posts": [
        {
        "PostsUId": 3,
        "Type": "Moview",
        "Title": "Food",
        "Summary": "Get up to 5x leverage with 0% interest ",
        "TagList": [
            "crypto",
            "bitcoin"
            ]
        }
    ]
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 14. Register new User API
This API creates a new User

    POST  /user

#### Example Request:

    {
        "Username": "user",
        "Password": "user123",
        "About": "About user",
        "Emailid": "user@gmail.com",
        "Tags": "cricket,football,bitcoin"
    }
    

##### Header:

    Authorization: Access token


#### Example Responses:

    {
        "result": "New user successfully created"
    }


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request


#### Mandatory Fields:

-   Username: Must be unique
-   Emailid: Must be unique
-   Password
-   About



#### 15. Get User Profile API
This API gets the profile details of a registered User

    GET  /user

##### Header:

    Authorization: Access token


#### Example Responses:

    {
        "Username": "user",
        "About": "About user",
        "Emailid": "user@gmail.com",
        "Tags": "cricket,football,bitcoin"
    }


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request




#### 16. Get User Feed API
This API gets the current user's feed

    GET  /user/feed

##### Header:

    Authorization: Access token


#### Example Responses:

    [
        {
            "PostsUId": 1,
            "Type": "Blockchain",
            "Title": "Trade on Margin with 0% Interest",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
            "CreatedAt": "2022-04-01T13:32:05.330474-04:00",
            "UpdatedAt": "2022-04-01T13:32:05.330474-04:00",
            "TagList": null,
            "Tags": "Crypto,Bitcoin"
        },
        {
            "PostsUId": 2,
            "Type": "Cricket",
            "Title": "Cricket 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
            "CreatedAt": "2022-04-01T13:32:37.540434-04:00",
            "UpdatedAt": "2022-04-01T13:32:37.540434-04:00",
            "TagList": null,
            "Tags": "Cricket"
        },
        {
            "PostsUId": 3,
            "Type": "Football",
            "Title": "Football 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
            "CreatedAt": "2022-04-01T13:32:56.863487-04:00",
            "UpdatedAt": "2022-04-01T13:32:56.863487-04:00",
            "TagList": null,
            "Tags": "Football"
        }
    ]


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request



#### 17. Get User Feed API
This API gets recommended posts for the current user based on the users' preferred tags

    GET  /user/recommended

##### Header:

    Authorization: Access token


#### Example Responses:

    [
        {
            "PostsUId": 1,
            "Type": "Blockchain",
            "Title": "Trade on Margin with 0% Interest",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
            "CreatedAt": "2022-04-01T13:32:05.330474-04:00",
            "UpdatedAt": "2022-04-01T13:32:05.330474-04:00",
            "TagList": null,
            "Tags": "Crypto,Bitcoin"
        },
        {
            "PostsUId": 2,
            "Type": "Cricket",
            "Title": "Cricket 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
            "CreatedAt": "2022-04-01T13:32:37.540434-04:00",
            "UpdatedAt": "2022-04-01T13:32:37.540434-04:00",
            "TagList": null,
            "Tags": "Cricket"
        },
        {
            "PostsUId": 3,
            "Type": "Football",
            "Title": "Football 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
            "CreatedAt": "2022-04-01T13:32:56.863487-04:00",
            "UpdatedAt": "2022-04-01T13:32:56.863487-04:00",
            "TagList": null,
            "Tags": "Football"
        }
    ]


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request

#### 18. Upload Image API

This API is used for upload images for user profile picture.

```
POST  /uploadImage
```
##### Header:

    Authorization: Access token
#####  Example Request Body:

```
myfile = abc.png
```

##### Example Responses:

```
{
    "message": "Successfully Uploaded File"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 19. Get Uploaded Image API

This API is used to get user's profile picture.

```
GET  /uploadImage
```
##### Header:

    Authorization: Access token
##### Example Responses:

```
{
    "Image_path": "{username}/{imagename}"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 20. Get Single Draft  API

This API is used to get user's created single draft.

```
GET  /draft/{post_id}
```
##### Header:

    Authorization: Access token
##### Example Responses:

```
{
"PostsUId": 6,
"Type": "Movie",
"Title": "New Movie",
"Summary": "test",
"Content": "test",
"Linked_Post": 0,
"Status": "1",
"ReactionCount": 3,
"CreatedAt": "2022-04-13T20:11:07.945939-04:00",
"UpdatedAt": "2022-04-13T20:11:07.945939-04:00",
"Image": "",
"TagList": [
"Sad",
"Happy"
],
"Tags": "Sad,Happy"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 21. Get All Draft API

This API is used to get all drafts created by the user

```
GET  /draft
```
##### Header:

    Authorization: Access token

##### Example Responses:

```
{
    "Posts": [
{
"PostsUId": 6,
"Type": "Movie",
"Title": "New Movie",
"Summary": "test",
"Content": "test",
"Linked_Post": 0,
"Status": "1",
"ReactionCount": 3,
"CreatedAt": "2022-04-13T20:11:07.945939-04:00",
"UpdatedAt": "2022-04-13T20:11:07.945939-04:00",
"Image": "",
"TagList": [
"Sad",
"Happy"
],
"Tags": "Sad,Happy"
},
        {
"PostsUId": 5,
"Type": "Book",
"Title": "New Book",
"Summary": "test",
"Content": "test",
"Linked_Post": 0,
"Status": "1",
"ReactionCount": 3,
"CreatedAt": "2022-04-13T20:11:07.945939-04:00",
"UpdatedAt": "2022-04-13T20:11:07.945939-04:00",
"Image": "",
"TagList": [
"Sad",
"Happy"
],
"Tags": "Sad,Happy"
}
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 22. Convert Draft to Post API

This API is used to change post status from draft to post.

```
POST  /toPost/{post_id}
```
##### Header:

    Authorization: Access token

##### Example Responses:

```
{
"message" : "Draft convereted to Post"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 23. Get All Notifications API

This API is used to get all the notifications related to the user.

```
GET  /notification
```
##### Header:

    Authorization: Access token


##### Example Responses:

```
{
"AllNotifications": [
	{
		"NId": 8,
		"Userid": 1,
		"Message": "User {username} like your post {posttitle}",
		"Path": "/post/1",
		"CreatedAt": "2022-04-18T16:06:25.470515-04:00",
	"Read": 0
	}
  ]
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 24. Delete Notifications API

This API is used to delete a specific notification.

```
DELETE  /notification/{notificationid}
```
##### Header:

    Authorization: Access token


##### Example Responses:

```
{
"message" : "Notification Successfuly deleted"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 25. Read a Single Notifications API

This API is used to change read status of given notification.

```
GET  /notification/{notificationid}
```
##### Header:

    Authorization: Access token


##### Example Responses:

```
{
"message" : "Notification Successfuly read"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 26. Read a All Notifications API

This API is used to change read status of given notification.

```
GET  /allnotification
```
##### Header:

    Authorization: Access token


##### Example Responses:

```
{
"message" : "All Notification Successfuly read"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 27. GET Posts for a Tag API
This API gets all posts that have the given tag

    GET  /post/tag/{tag_name}

##### Header:

    Authorization: Access token


#### Example Responses:

    [
        {
            "PostsUId": 1,
            "Type": "Blockchain",
            "Title": "Trade on Margin with 0% Interest",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
	    "ReactionCount": 3,
            "CreatedAt": "2022-04-01T13:32:05.330474-04:00",
            "UpdatedAt": "2022-04-01T13:32:05.330474-04:00",
            "TagList": null,
            "Tags": "Crypto,Bitcoin,Life"
        },
        {
            "PostsUId": 2,
            "Type": "Cricket",
            "Title": "Cricket 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
	    "ReactionCount": 3,
            "CreatedAt": "2022-04-01T13:32:37.540434-04:00",
            "UpdatedAt": "2022-04-01T13:32:37.540434-04:00",
            "TagList": null,
            "Tags": "Cricket, Life"
        },
        {
            "PostsUId": 3,
            "Type": "Football",
            "Title": "Football 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
	    "ReactionCount": 3,
            "CreatedAt": "2022-04-01T13:32:56.863487-04:00",
            "UpdatedAt": "2022-04-01T13:32:56.863487-04:00",
            "TagList": null,
            "Tags": "Football, Life"
        }
    ]


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 28. GET Other User Profile API
This API gets the profile details of a registered User

    GET  /user/profile/{user_id}

##### Header:

    Authorization: Access token


#### Example Responses:

    {
        "Username": "user",
        "About": "About user",
	"Profile Picture": "{image_path}"
    }


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 29. Add Post to reading list API

This API is used to add a post to the current users reading list.

```
POST  /readinglist/{post_id}
```
##### Header:

    Authorization: Access token

##### Example Responses:

```
{
"message" : "Post added to reading list"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 30. GET reading list of current user API
This API gets all posts that the current user has added to their reading list

    GET  /readinglist

##### Header:

    Authorization: Access token


#### Example Responses:

    [
        {
            "PostsUId": 1,
            "Type": "Blockchain",
            "Title": "Trade on Margin with 0% Interest",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
	    "ReactionCount": 3,
            "CreatedAt": "2022-04-01T13:32:05.330474-04:00",
            "UpdatedAt": "2022-04-01T13:32:05.330474-04:00",
            "TagList": null,
            "Tags": "Crypto,Bitcoin,Life"
        },
        {
            "PostsUId": 2,
            "Type": "Cricket",
            "Title": "Cricket 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
	    "ReactionCount": 3,
            "CreatedAt": "2022-04-01T13:32:37.540434-04:00",
            "UpdatedAt": "2022-04-01T13:32:37.540434-04:00",
            "TagList": null,
            "Tags": "Cricket, Life"
        },
        {
            "PostsUId": 3,
            "Type": "Football",
            "Title": "Football 123",
            "Summary": "Get up to 5x leverage with 0% interest ",
            "Content": "Last year we launched Margin Trading on the Blockchain.com Exchange, giving users in over 150 supported countries the ability to trade with up to 5x leverage.",
            "Linked_Post": 0,
            "Status": "Post",
	    "ReactionCount": 3,
            "CreatedAt": "2022-04-01T13:32:56.863487-04:00",
            "UpdatedAt": "2022-04-01T13:32:56.863487-04:00",
            "TagList": null,
            "Tags": "Football, Life"
        }
    ]


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 31. Remove Post from reading list API

This API is used to remove a post from the current users reading list.

```
DELETE  /readinglist/{post_id}
```
##### Header:

    Authorization: Access token

##### Example Responses:

```
{
"message" : "Post removed from reading list"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable

#### 32. Add reaction to Post API

This API is used to add a reaction to a post by the current users.

```
POST  /react/{post_id}
```
##### Header:

    Authorization: Access token

##### Example Responses:

```
{
"message" : "Reaction added to Post"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 33. Remove reaction to Post API

This API is used to remove a previously added reaction to a post by the current users.

```
DELETE  /react/{post_id}
```
##### Header:

    Authorization: Access token

##### Example Responses:

```
{
"message" : "Reaction removed from Post"
}
```

##### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable


#### 34. GET list of Users who reacted on a post API
This API gets the list of users who have reacted to the given post

    GET  /react/{post_id}

##### Header:

    Authorization: Access token


#### Example Responses:

    [
	    {
		"Username": "user1",
		"About": "About user1",
		"Profile Picture": "{image_path}"
	    },
	    {
		"Username": "user2",
		"About": "About user2",
		"Profile Picture": "{image_path}"
	    },
	    {
		"Username": "user3",
		"About": "About user3",
		"Profile Picture": "{image_path}"
	    }
    ]


#### Status Codes:

-   **200**: Status OK
-   **400**: Bad Request
-   **500**: Internal Server Error
-   **503**: Service Unavailable



