# Schema
***

## `users`
***

| **Column Name** |**Data Type**|       **Details**       |
|:---------------:|:-----------:|:-----------------------:|
|`id`             | integer     |not null, primary key    |
|`username`       | string      |not null, indexed, unique|
|`email`          | string      |not null, indexed, unique|
|`session_token`  | string      |not null, indexed, unique|
|`password_digest`| string      |not null                 |    
|`created_date`   | datetime    |not null                 |
|`edited_date`    | datetime    |not null                 |

***

## `posts`
***
| **Column Name** |**Data Type**|       **Details**       |
|:---------------:|:-----------:|:-----------------------:|
***

## `comments`
***
| **Column Name** |**Data Type**|       **Details**       |
|:---------------:|:-----------:|:-----------------------:|
***

## `follows`
***
| **Column Name** |**Data Type**|       **Details**       |
|:---------------:|:-----------:|:-----------------------:|
***

## `likes`
***
| **Column Name** |**Data Type**|       **Details**       |
|:---------------:|:-----------:|:-----------------------:|
***

## `reblog`
***
| **Column Name** |**Data Type**|       **Details**       |
|:---------------:|:-----------:|:-----------------------:|
***

