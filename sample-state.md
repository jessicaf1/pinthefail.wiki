```js 
entities: {
    users: {
        1: {id: 1,
            username: "jlf1988", 
            pinnedBoards: [1, 2],
            pinnedPins: [2, 7]
        },
        2: {id: 2,
            username: "peggysue42", 
            pinnedBoards: [0, 2],
            pinnedPins: [2]
        }
    },
    boards: {
        1: {
            id: 1, 
            name: "vampire diaries",
            pins: [4, 3],
            userid: 1
        }
        2: {
            id: 1, 
            name: "twilight rox",
            pins: [1, 2],
            userid: 2
        }

    }
    pins: {
        7: {id: 7, 
        name: "bella is sooo weird",
        image_url: "https://www.google.com/imgres?imgurl=https%3A%2F%2Fm.media-amazon.com%2Fimages%2FM%2FMV5BNDMwNjAzNzYwOF5BMl5BanBnXkFtZTcwMDY5NzcyMw%40%40._V1_.jpg&imgrefurl=https%3A%2F%2Fwww.imdb.com%2Ftitle%2Ftt1325004%2F&docid=NdhyrQ1VfBM3MM&tbnid=aRUwXL4WEDL2bM%3A&vet=10ahUKEwibgcGhj-3kAhWhnOAKHSPqADUQMwh9KAIwAg..i&w=1387&h=2048&bih=611&biw=1335&q=twilight&ved=0ahUKEwibgcGhj-3kAhWhnOAKHSPqADUQMwh9KAIwAg&iact=mrc&uact=8"
        }
        4: {id: 4, 
        name: "",
        image_url: ""
        }
       
    }
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Invalid username and/or password"],
       addpin: ["Pin has already been added to board"]
  },
  session: { currentUserId: 11 }
}


```