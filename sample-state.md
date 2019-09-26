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
            name: "small things",
            pins: [4, 3],
            userid: 1
        }
        2: {
            id: 1, 
            name: "roses by the stairs",
            pins: [1, 2],
            userid: 2
        }

    }
    pins: {
        7: {id: 7, 
        name: "rose",
        board_id: 1,
        user_id: 1,
        image_url: "https://www.google.com/imgres?imgurl=https%3A%2F%2Fsite-files.fiftyflowers.com%2FFiftyFlowers%2FImage%2FProduct%2FHot-Lady2-350_de950408.jpg&imgrefurl=https%3A%2F%2Fwww.fiftyflowers.com%2Fproduct%2Fhot-lady-hot-pink-rose.htm&docid=B4OcWXRiG5j1IM&tbnid=ZdJ7EqYJZAjdwM%3A&vet=10ahUKEwjRz47yve3kAhVrUd8KHXxNAFAQMwh-KAIwAg..i&w=350&h=350&bih=655&biw=1335&q=rose&ved=0ahUKEwjRz47yve3kAhVrUd8KHXxNAFAQMwh-KAIwAg&iact=mrc&uact=8"

        }
        2: {id: 2, 
        name: "small thing",
        board_id: 2,
        user_id: [1,2] //(I believe this will be some sort of polymorphic association, but not entirely sure how to do this here)
        image_url: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQZGOtK0cGbvV2OA_IA5vvgtD805uTwOCQaV4ZAqllLzUpe3DpsNg"
        }
       
    }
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