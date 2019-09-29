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
   + ProfileComponent 

+ /users/boards
   + UserBoards

+ users/boards/boardId
   + BoardShow

+ /boards
    + BoardIndex
         + BoardIndexItem

+ /boards/:boardId 
    + BoardShow

+ /boards/:boardId/edit
    + BoardForm

+ /boards/pins (pinterest does not have a /pins - should I?)
    + PinsIndex
         + PinsIndexItem 