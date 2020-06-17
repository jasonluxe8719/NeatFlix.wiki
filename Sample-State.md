```js
{
entities: {
  users: {
    1: {
      id: 1,
      username: "Jason",
      myListVideoIds: [3, 5],
    },
    2: {
      id: 2,
      username: "Amy",
      myListVideoIds: [3, 10],
    }
  },
  genres: {
    6: {
      id: 6,
      type: "Reality",
      videoIds: [3],
    },
    7: {
      id: 7,
      type: "K-dramas",
      videoIds: [5, 10],
    }
  },
  videos: {
   3: {
     id: 3,
     title: "Terrace House",
     description: "Six strangers share a fabulous house in Tokyo",
     userIds: [1, 2],
     genreId: 6,
     },
   5: {
     id: 5,
     title: "Kingdom",
     description: "The crown prince becomes only hope against a mysterious plague overtaking the land",
     imgUrl: "https://m.media-amazon.com/images/M/MV5BNTBlZmE4YzItNTY5Mi00NmIxLTlhZTAtOWIxNjFlNTMzNmI1XkEyXkFqcGdeQXVyMTMxODk2OTU@._V1_SY1000_CR0,0,675,1000_AL_.jpg",
     userIds: [1],
     genreId: 7,
     },
   10: {
     id: 10,
     title: "Itaewon Class",
     description: "In a colorful Seoul neighborhood, an ex-con fights to make his ambitious dreams a reality",
     userIds: [2],
     genreId: 7,
    }
  },
},
ui: {
  loading: true/false
},
errors: {
  login: ["Incorrect username/password combination"],
  
```