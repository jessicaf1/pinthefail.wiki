```js 
entities: {
    users: {
        1: {id: 1,
            username: "jlf1988", 
            pinnedBoards: [1],
            followedUserIds: [2],
            followedBoardIds: [1]
        },
        2: {id: 2,
            username: "peggysue42", 
            pinnedBoards: [2],
            followedUserIds: [1],
            followedBoardIds: [2]
        }
    },
    boards: {
        1: {
            id: 1, 
            name: "small things",
            pins: [2],
            userid: 1
        }
        2: {
            id: 1, 
            name: "roses by the stairs",
            pins: [7],
            userid: 2
        }
    },
    pins: {
        7: {id: 7, 
        name: "rose",
        boardId: 1,
        userId: 1,
        }
        2: {id: 2, 
        name: "a tiny thing",
        boardId: 2,
        userId: [1,2] //(I believe this will be some sort of polymorphic association, but not entirely sure how to do this here)
        }
    },
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Invalid username and/or password"],
      addpin: ["Pin has already been added to board!"]
  },
  session: { currentUserId: 11 }
}


```