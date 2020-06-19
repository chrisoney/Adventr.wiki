
# Schema
***

![](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/d5cd8efe-9ab6-4f2d-8521-9dc37cd9523e/dcaj5vu-3809d6af-e73b-4921-9c54-417d59a5692c.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOiIsImlzcyI6InVybjphcHA6Iiwib2JqIjpbW3sicGF0aCI6IlwvZlwvZDVjZDhlZmUtOWFiNi00ZjJkLTg1MjEtOWRjMzdjZDk1MjNlXC9kY2FqNXZ1LTM4MDlkNmFmLWU3M2ItNDkyMS05YzU0LTQxN2Q1OWE1NjkyYy5wbmcifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6ZmlsZS5kb3dubG9hZCJdfQ.nnM8m7GkeUNWceTtN4lKhIVsV90KEhpRnXcvH1HTLro)


## `users`
***

|   **Column Name**   |**Data Type**|        **Details**        |
|:-------------------:|:-----------:|:-------------------------:|
| `id`                | integer     | not null, primary key     |
| `username`          | string      | not null, indexed, unique |
| `email`             | string      | not null, indexed, unique |
| `guild_name`        | string      |                           |
| `guild_description` | string      |                           |
| `session_token`     | string      | not null, indexed, unique |
| `password_digest`   | string      | not null                  |    
| `created_date`      | datetime    | not null                  |
| `edited_date`       | datetime    | not null                  |

* index on `[username, email, session_token] unique: true`

***

## `quests`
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

* index on `[author_id] unique: true`
* `[author_id]` refers to `users`
***

## `reblogs`
***
| **Column Name**  |**Data Type**|           **Details**            |
|:----------------:|:-----------:|:--------------------------------:|
| `id`             | integer     | not null, primary key            |
| `reblogger_id`   | integer     | not null, indexed, foreign key   |
| `quest_id`       | integer     | not null, indexed, foreign key   |
| `body`           | string      | not null                         |
| `created_date`   | datetime    | not null                         |
| `edited_date`    | datetime    | not null                         |

* index on `[reblogger_id, quest_id] unique: true`
* `reblogger_id` refers to `users`
* `quest_id` refers to `quests`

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

* index on `[follower_id, followed_id] unique: true`
* `follower_id` refers to `users`
* `followed_id` refers to `users`

***

## `likes`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `liker_id`      | integer     | not null, indexed, foreign key   |
| `quest_id`      | integer     | not null, indexed, foreign key   |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* index on `[liker_id, quest_id] unique: true`
* `liker_id` refers to `users`
* `quest_id` refers to `quests`

***

## `tags`
***
| **Column Name** |**Data Type**|           **Details**            |
|:---------------:|:-----------:|:--------------------------------:|
| `id`            | integer     | not null, primary key            |
| `tag_name`      | string      | not null, indexed                |
| `created_date`  | datetime    | not null                         |
| `edited_date`   | datetime    | not null                         |

* index on `[tag_name] unique: true`
***

## `quest_tags`
***
| **Column Name**  |**Data Type**|           **Details**            |
|:----------------:|:-----------:|:--------------------------------:|
| `id`             | integer     | not null, primary key            |
| `quest_id`       | integer     | not null, indexed, foreign key   |
| `tag_id`         | integer     | not null, indexed, foreign key   |
| `created_date`   | datetime    | not null                         |
| `edited_date`    | datetime    | not null                         |

* index on `[quest_id, tag_id] unique: true`
* `quest_id` refers to `quests`
* `tag_id` refers to `tags`

***

