# Routes


## Application endpoints

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /application  |[creates new application](#create-a-new-application)  |
| GET           | /application/:token  |[returns chats in application](#return-chats-in-application)|
| DELETE        | /application/:token  |[deletes an application](#delete-an-application)|
| PUT           | /application/:token  |[updates application](#update-an-application)|

## Chat endpoints

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /application/:token/chat  |[creates a new chat](#create-a-new-chat)  |
| GET           | /application/:token/chat/:chat_number  |[returns a chat]|
| DELETE        | /application/:token/chat/:chat_number  |deletes chat|
| GET           | /application/:token/chat  |returns chats of an application|

## Message endpoints
| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /application/:token/chat/:chat_number/message  |creates a new message  |
| GET           | /application/:token/chat/:chat_number/message  |returns a messages of a chat|
| GET           | /application/:token/chat/:chat_number/message/:message_number  |returns a messages of a chat|
| DELETE        | /application/:token/chat/:chat_number/message/:message_number  |deletes chat|
| PUT           | /application/:token/chat/:chat_number/message/:message_number  |update a message|
| GET           | /application/:token/chat/:chat_number/message/search/:query  |searches messages of a chat|



## Create a new application

* **URL**

    /application

* **Description**

    Creates a new application

* **Method**

    POST

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. name: string


*  **cURL command**
    ```curl
    curl -d "name=cool app name" -X POST http://localhost:3001/api/v1/application
    ```

*  **Success Response**
    * status code: 201
        ```json
        {
            "token": "6e5d6a2933fcb31c23de"
        }
        ```
*  **Error Response**
    * status code: 500
        ```json
        {}
        ```



## Return chats in application

* **URL**

    /application/:token

* **Description**

    Returns an application
    

* **Method**

    GET
    

* **Headers**

    

* **Request Params**

    token: string

*  **cURL command**
    ```bash
    curl http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de
    ```

*  **Success Response**
    * status code: 200
        ```json
        {
            "token": "6e5d6a2933fcb31c23de",
            "name": "cool app name",
            "chats_count": 0,
            "created_at": "2022-06-09T10:27:06.665Z",
            "updated_at": "2022-06-09T10:27:06.665Z"
        }
        ```
  

*  **Error Response**
    * status code: 500
        ```json
        {
            "error: "application not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
    
  
    
## Delete an application

* **URL**

    /application/:token

* **Description**

    Deletes an application
    

* **Method**

    DELETE
    

* **Headers**

    

* **Request Params**

    token: string

*  **cURL command**
    ```bash
    curl -X DELETE http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de
    ```

*  **Success Response**
    * status code: 200
        ```json
        {}
        ```
  

*  **Error Response**
    * status code: 404
        ```json
        { 
            "error": "application not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
    
    
## Update an application

* **URL**

    /application/:token

* **Description**

    Updates an application
    

* **Method**

    PUT
    

* **Headers**

    

* **Request Params**

    token: string

*  **cURL command**
    ```bash
    curl -X PUT http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de -d 'name=even cooler name'
    ```

*  **Success Response**
    * status code: 200
        ```json
        {
            "name":"even cooler name",
            "token":"c4c75418e264ec6985c5",
            "chats_count":0,
            "created_at":"2022-06-09T11:10:04.432Z",
            "updated_at":"2022-06-09T11:10:20.067Z"
        }
        ```
  

*  **Error Response**
    * status code: 404
        ```json
        {"error: "application not found"}
        ```
    * status code: 500
        ```json
        {}
        ```

***



## **/application/:token/chat**

* **URL**

    /application/:token/chat

* **Description**

    Creates a new chat in an application

* **Method**

    POST

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string


*  **cURL command**
    ```curl
    curl -X POST http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat
    ```

*  **Success Response**
    * status code: 201
    ```json
    {
        "number": 1
    }
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        
        
## **/application/:token/chat/:chat_number**

* **URL**

    /application/:token/chat

* **Description**

    Returns a chat

* **Method**

    GET

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer


*  **cURL command**
    ```curl
    curl http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1
    ```

*  **Success Response**
    * status code: 200
    ```json
    {
        "number": 1,
        "messages_count": 0,
        "created_at": "2022-06-09T11:31:42.682Z",
        "updated_at": "2022-06-09T11:31:42.682Z",
        "application_id": 8
    }
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```

## **/application/:token/chat/:chat_number**

* **URL**

    /application/:token/chat

* **Description**

    Deletes a chat

* **Method**

    DELETE

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer


*  **cURL command**
    ```curl
    curl -X DELETE http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1
    ```

*  **Success Response**
    * status code: 200
    ```json
    {}
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        
        
        
        
## **/application/:token/chat**

* **URL**

    /application/:token/chat

* **Description**

    Returns chats of an application

* **Method**

    GET

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer


*  **cURL command**
    ```curl
    curl -X DELETE http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat
    ```

*  **Success Response**
    * status code: 200
    ```json
    {
        {
            "id": 1,
            "number": 1,
            "messages_count": 0,
            "created_at": "2022-06-09T11:47:26.201Z",
            "updated_at": "2022-06-09T11:47:26.201Z",
            "application_id": 1
        },
        {
            "id": 2,
            "number": 2,
            "messages_count": 10,
            "created_at": "2022-06-09T11:47:26.879Z",
            "updated_at": "2022-06-09T11:47:26.879Z",
            "application_id": 1
        },
        {
            "id": 3,
            "number": 3,
            "messages_count": 20,
            "created_at": "2022-06-09T11:47:27.522Z",
            "updated_at": "2022-06-09T11:47:27.522Z",
            "application_id": 1
        }
    
    }
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        

***



## **/application/:token/chat/:chat_number/message**

* **URL**

    /application/:token/chat/:chat_number/message

* **Description**

    Creates a new message in a chat

* **Method**

    POST

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    1. chat_number: integer


*  **cURL command**
    ```curl
    curl -X POST http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1/message
    ```

*  **Success Response**
    * status code: 201
    ```json
    {number: 1}
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        or
        
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        
        
## **/application/:token/chat/:chat_number/message**

* **URL**

    /application/:token/chat/:chat_number/message

* **Description**

    Returns messages of a chat

* **Method**

    GET

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer


*  **cURL command**
    ```curl
    curl http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1/message
    ```

*  **Success Response**
    * status code: 200
    ```json
    {
        
    }
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```

## **/application/:token/chat/:chat_number/message/:message_number**

* **URL**

    /application/:token/chat/:chat_number/message/:message_number

* **Description**

    Returns a message

* **Method**

    GET

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer
    3. message_number: integer


*  **cURL command**
    ```curl
    curl http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1/message/1
    ```

*  **Success Response**
    * status code: 200
    ```json
    {}
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        
        
        
        
## **/application/:token/chat/:chat_number/message/:message_number**

* **URL**

    /application/:token/chat

* **Description**

    Deletes a message

* **Method**

    DELETE

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer
    3. message_number: integer


*  **cURL command**
    ```curl
    curl -X DELETE http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1/message/1
    ```

*  **Success Response**
    * status code: 200
    ```json
    {}
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        
## **/application/:token/chat/:chat_number/message/:message_number**

* **URL**

    /application/:token/chat

* **Description**

    Delets a message

* **Method**

    PUT

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer
    3. message_number: integer


*  **cURL command**
    ```curl
    curl -X PUT http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1/message/1 -d "content=new message content"
    ```

*  **Success Response**
    * status code: 200
    ```json
    {}
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
        
        
## **/application/:token/chat/:chat_number/message/:message_number/search/:query**

* **URL**

    /application/:token/chat/:chat_number/message/:message_number/search/:query

* **Description**

    Performs a partial search on messages of a chat

* **Method**

    GET

* **Headers**

    `Content-Type: application/x-www-form-urlencoded`

* **Request Params**

    1. token: string
    2. chat_number: integer
    3. message_number: integer
    4. query: string


*  **cURL command**
    ```curl
    curl http://localhost:3001/api/v1/application/6e5d6a2933fcb31c23de/chat/1/message/1/search/whatWeAreLookingFor
    ```

*  **Success Response**
    * status code: 200
    ```json
    {}
    ```
*  **Error Response**
    * status code: 404
        ```json
        {
            "error": "application not found"
        }
        ```
        ```json
        {
            "error": "chat not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```


   
        


   
   