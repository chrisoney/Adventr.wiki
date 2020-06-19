## Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * main component
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
* `/guilds/:user_id`
  * `GuildComponent`
    * `QuestIndex`
      * `QuestIndexItem`
* `/guilds/:user_id/edit`
  * `GuildForm`
* `/new/:type`
  * `QuestForm`
* `/edit/:type/:id`
  * `QuestForm`
* `/explore`
  * `QuestIndex`
    * `QuestIndexItem`
* `/likes`
  * `QuestIndex`
    * `QuestIndexItem`
* `/following`
  * `GuildIndex`
    * `GuildIndexItem`
* `/guild/:handle`
  * `QuestIndex`
    * `QuestIndexItem`
