```js
{
entities: {
  users: {
    1: {
      id: 1,
      email: "jasonpark@aa.io",
      favorites: [8, 9],
    },
    2: {
      id: 2,
      email: "fernando@torres.com",
      favorites: [10],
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
      videoIds: [3],
    },
    7: {
      id: 7,
      name: "K-dramas",
      videoIds: [5, 20],
    }
  },
  videos: {
   3: {
     id: 3,
     title: "Terrace House",
     description: "Six strangers share a fabulous house in Tokyo",
     imgUrl: "https://miro.medium.com/max/960/1*_5zBm8p-LKlteC648dVQ5Q.jpeg",
     genreId: 6,
     },
   5: {
     id: 5,
     title: "Kingdom",
     description: "The crown prince becomes only hope against a mysterious plague overtaking the land",
     imgUrl: "https://m.media-amazon.com/images/M/MV5BNTBlZmE4YzItNTY5Mi00NmIxLTlhZTAtOWIxNjFlNTMzNmI1XkEyXkFqcGdeQXVyMTMxODk2OTU@._V1_SY1000_CR0,0,675,1000_AL_.jpg",
     genreId: 7,
     },
   20: {
     id: 20,
     title: "Itaewon Class",
     description: "In a colorful Seoul neighborhood, an ex-con fights to make his ambitious dreams a reality",
     imgUrl: "https://occ-0-1068-92.1.nflxso.net/dnm/api/v6/X194eJsgWBDE2aQbaNdmCXGUP-Y/AAAABRQyH2U1o2ZJ1BbK-b0YMEzyxK1NkTvIhSvmLJCBvpeZG7tHRXeT06hurw7lvIKpJYNMDhHsqnu61RZcRjxQQVagy1Vs-D1RhkVekWaf1DGDeOrzjv38yby2rYNvZw.jpg?r=70a",
     genreId: 7,
    }
  },
},
ui: {
  loading: true/false
},
errors: {
  login: ["Incorrect username/password combination"]
}
```