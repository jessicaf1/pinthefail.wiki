### component organization:
+ root
    + app 
        + navbar
        + main components 
        + footer 

**routes to render components:**

+ /
   + Splash

+ /login
   + SessionForm

+ /signup
   + SessionForm

+ /feed
   + PinsIndex

+ /users/:userID
   + ProfileComponent, UserBoardsIndex, UserBoardIndexItems

+ /users/boards
   + UserBoards

+ users/boards/boardId
   + BoardShow

+ users/:id/boards
    + render user's information and board component 

+ users/:id/boards/:boardId
    + renders PinIndex and PinIndexItems //do you mean for a specific board?

+ users/:id/pins
    + render user's information and pin component 

+ /boards
    + BoardIndex
         + BoardIndexItem

+ /boards/:boardId 
    + BoardShow
