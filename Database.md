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



 


   