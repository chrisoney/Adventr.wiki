
# Schema
***

![](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/d5cd8efe-9ab6-4f2d-8521-9dc37cd9523e/dcaj5vu-3809d6af-e73b-4921-9c54-417d59a5692c.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOiIsImlzcyI6InVybjphcHA6Iiwib2JqIjpbW3sicGF0aCI6IlwvZlwvZDVjZDhlZmUtOWFiNi00ZjJkLTg1MjEtOWRjMzdjZDk1MjNlXC9kY2FqNXZ1LTM4MDlkNmFmLWU3M2ItNDkyMS05YzU0LTQxN2Q1OWE1NjkyYy5wbmcifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6ZmlsZS5kb3dubG9hZCJdfQ.nnM8m7GkeUNWceTtN4lKhIVsV90KEhpRnXcvH1HTLro)


## `users`
***

|   **Column Name**  |**Data Type**|        **Details**        |
|:------------------:|:-----------:|:-------------------------:|
| `id`               | integer     | not null, primary key     |
| `username`         | string      | not null, indexed, unique |
| `email`            | string      | not null, indexed, unique |
| `blog_title`       | string      | not null                  |
| `blog_description` | string      | not null                  |
| `session_token`    | string      | not null, indexed, unique |
| `password_digest`  | string      | not null                  |    
| `created_date`     | datetime    | not null                  |
| `edited_date`      | datetime    | not null                  |

* The user is the guild member
* Blog title would be the name of the guild they represent
* Blog description would be information about the guild

***

## `posts`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `author_id`     | integer     | not null, indexed, foreign key   |
| `title`         | string      | not null                         |
| `description`   | string      |                                  |
| `type`          | string      | not null                         |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* A post is a quest
* Author refers to the guild member (user) who posted it
***

## `reblogs`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `author_id`     | integer     | not null, indexed, foreign key   |
| `post_id`       | integer     | not null, indexed, foreign key   |
| `body`          | string      | not null                         |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* A reblog is sharing the quest
* Body is additional information that the guild member wants to add to the quest's information

***

## `follows`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `follower_id`   | integer     | not null, indexed, foreign key   |
| `followed_id`   | integer     | not null, indexed, foreign key   |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* A user guild member my follow another guild member to have easier access to their quests

***

## `likes`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `liker_id`      | integer     | not null, indexed, foreign key   |
| `post_id`       | integer     | not null, indexed, foreign key   |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* Temporary name. A guild member directing attention to a quest

***

## `tags`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `tag_name`      | string      | not null                         |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* Tags refer to classes (Wizard, paladin, ranger, etc) to outline what party members/composition are ideal for the quest

***

## `post_tags`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `post_id`       | integer     | not null, indexed, foreign key   |
| `tag_id`        | integer     | not null, indexed, foreign key   |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* Join table for posts and tags

***

