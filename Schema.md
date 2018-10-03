## Users
| column name  | data type  | details  | 
|---|---|---|
| id  |  integer | not null, primary key  |  
| user_channel_id  |  integer | not null, indexed, foreign ke  |  
| username  |  string | not null, indexed  |   
| email  | string  | not null, indexed, unique  | 
| password_digest  | string  | not null  |   
| session_token  | string  |  not null, indexed, unique |   
| created_at  |datetime   | not null  |  
| updated_at  |  datetime |  not null | 
|   |   |   |    
- index on username, unique: true
- index on session_token, unique: true

## Messages
| column name  | data type  | details  | 
|---|---|---|
| id  |  integer | not null, primary key  |   
| body  |  string | not null  |   
| author_id  | integer  | not null, indexed, foreign key  |  
| channel_id  | integer  | not null, indexed, foreign key  |  
| created_at  |datetime   | not null  |  
| updated_at  |  datetime |  not null | 
|   |   |   |  
- author_id references users

## Channels 
| column name  | data type  | details  | 
|---|---|---|
| id  |  integer | not null, primary key  |   
| user_channel_id  |  integer | not null, indexed, foreign ke  |  
| author_id  |  integer | not null, indexed, foreign key  |  
| direct_message_channel  |  boolean | includes {true, false}  |  
| created_at  |datetime   | not null  |  
| updated_at  |  datetime |  not null | 
|   |   |   |  
- author_id references users
- direct_message_channel
- direct message channels and regular channels are treated the same for the most part and are thus in the same table

## UserChannel
| column name  | data type  | details  | 
|---|---|---|
| id  |  integer | not null, primary key  |   
| user_id  |  integer | not null, indexed, foreign key  |
| channel_id  |  integer | not null, indexed, foreign key  |
|   |   |   |  
- join table: channel has many user and user has many channels