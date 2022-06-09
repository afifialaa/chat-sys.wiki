# Application routes

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /application  |creates new application  |
| GET           | /application/:token  |returns chats in application|
| DELETE        | /application/:token  |deletes application|
| PUT           | /application/:token  |updates application|


## **/application**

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



## **/application/:token**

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
        {"error: "application not found"}
        ```
    * status code: 500
        ```json
        {}
        ```
    
  
    
## **/application/:token**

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
    * status code: 500
        ```json
        { 
            "error": "application not found"
        }
        ```
    * status code: 500
        ```json
        {}
        ```
    
    
## **/application/:token**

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
   