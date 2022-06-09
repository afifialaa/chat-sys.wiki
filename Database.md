# Tables

## Applications Table

| Field        | Type                  | Key|
| ------------- | -------------        |------------- |
| id          |   bigint| primary|
| token          |   varchar(255)| unique|
| name          |   varchar(255)| |
| chats_count          |   int| |
| created_at          |   datetime(6)| |
| updated_at          |   datetime(6)| |

## Chats Table

| Field        | Type                  | Key|
| ------------- | -------------        |------------- |
| id          |   bigint| primary|
| number          |   int| |
| messages_count          |   int| |
| created_at          |   datetime(6)| |
| updated_at          |   datetime(6)| |
| application_id          |   bigint | mul |


## Messages Table

| Field        | Type                  | Key|
| ------------- | -------------        |------------- |
| id          |   bigint| primary|
| content          |   varchar(255)| |
| number          |   int| |
| created_at          |   datetime(6)| |
| updated_at          |   datetime(6)| |
| chat_id          |   bigint | mul |


# ERD

<img width="932" alt="Screen Shot 2022-06-09 at 2 50 06 PM" src="https://user-images.githubusercontent.com/36817080/172851460-7300f08a-233f-4e65-b95e-f1e2aaba4f15.png">



 


   