```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Chris",
        email: "chris@gmail.com",
        guild_name: "Goblin Slayers",
        guild_description: "Just your friendly neighborhood adventurer's guild.",
        followers: [2,3],
        followings: [2],
        postIds: [1],
        likes: []
      },
      2: {
        id: 2,
        username: "CrixusTheDestroyer",
        email: "rainbowsNkittens53@yahoo.com",
        guild_name: "",
        guild_description: "",
        followers: [1],
        followings: [1],
        postIds: [2],
        likes: [1]
      },
      3: {
        id: 3,
        username: "HaleyComet",
        email: "hcomet@gmail.com",
        guild_name: "Haley's Comets",
        guild_description: "Don't mock the name",
        followers: [],
        followings: [1],
        postIds: [],
        likes: [1, 2]
      },
    },
    quests: {
      1: {
        id: 1,
        type: "text",
        title: "Ogre migrations",
        description: "Silver Rank: Ogres are migrating early this year. Defend Riverwatch and cull the herd if they come by. 50 silver for guard duty and another 10 silver for each hide",
        attachments: [],
        likesIds: [2, 3],
        authorId: 1      
      },
      2: {
        id: 2,
        type: "text",
        title: "Sewer Cleanup",
        description: "Bronze Rank: You know the drill. Giant rats. 8 copper per corpse, 7 if you track any of it on my floors.",
        attachments: [], 
        likesIds: [3],
        authorId: 2 
      },
      3: {
        id: 3,
        type: "img",
        title: "Dagger appraisal",
        description: "Found in Almeti ruins. May have poison enchantment",
        attachments: [],
        likesIds: [3],
        authorId: 2 
      },
    },
    reblogs: {
      1: {
         id: 1,
         author_id: 2,
         quest_id: 1,
         body: "Crixus will demolish any foe that crosses his path, so please lift the silver rank restriction."
      },
      2: {
         id: 2,
         author_id: 1,
         quest_id: 3,
         body: "We have an appraiser on staff, though it doesn't look enchanted. Just dirty."
      },
    },
    follows: {
      1: {
        id: 1,
        follower_id: 1,
        followed_id: 2
      },
      2: {
        id: 2,
        follower_id: 2,
        followed_id: 1
      },
      3: {
        id: 3,
        follower_id: 3,
        followed_id: 1
      },
    },
    likes: {
      1: {
        id: 1,
        postId: 1,
        userId: 2
      },
      2: {
        id: 2,
        postId: 2,
        userId: [1,3]
      },
    },
    tags: {
      1: {
        id: 1,
        tag_name: "Bronze Rank"
      },
      2: {
        id: 2,
        tag_name: "Silver Rank"
      },
      3: {
        id: 3,
        tag_name: "Fire specialist"
      },
      4: {
        id: 4,
        tag_name: "Necromancer"
      },
      5: {
        id: 5,
        tag_name: "Enchanter"
      },
    },
    quest_tags: {
      1: {
        id: 1,
        quest_id: 1,
        tag_id: 2
      },
      2: {
        id: 2,
        quest_id: 2,
        tag_id: 1
      },
      3: {
        id: 3,
        quest_id: 1,
        tag_id: 3
      },
      4: {
        id: 4,
        quest_id: 2,
        tag_id: 4
      },
      5: {
        id: 5,
        quest_id: 3,
        tag_id: 5
      },
    }, 
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    posts: ["Post can't be blank"],
  },
  session: { currentUserId: 1 }
}



```