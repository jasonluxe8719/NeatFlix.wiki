```js
{
entities: {
  users: {
    1: {
      id: 1,
      email: "jasonpark@aa.io"
    },
    2: {
      id: 2,
      email: "fernando@torres.com"
    }
  },
  favorites: {
     8: {
       id: 8,
       userId: 1,
       videoId: 3
     },
     9: {
       id: 9,
       userId: 1,
       videoId: 5
     },
    10: {
       id: 10,
       userId: 2,
       videoId: 20
     }
  },
  genres: {
    6: {
      id: 6,
      name: "Reality",
    },
    7: {
      id: 7,
      name: "K-dramas",
    }
  },
  videos: {
   3: {
     id: 3,
     title: "Terrace House",
     description: "Six strangers share a fabulous house in Tokyo",
     genreId: 6,
     },
   5: {
     id: 5,
     title: "Kingdom",
     description: "The crown prince becomes only hope against a mysterious plague overtaking the land",
     genreId: 7,
     },
   20: {
     id: 20,
     title: "Itaewon Class",
     description: "In a colorful Seoul neighborhood, an ex-con fights to make his ambitious dreams a reality",
     genreId: 7,
    }
  },
},
ui: {
  loading: true/false
},
errors: {
  login: ["Incorrect username/password combination"]
},
session: { 
   currentUserId: 1 
}
```