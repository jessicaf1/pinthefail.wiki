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

+ /boards/:boardID
       + BoardShow

+ /boards/pins
    + PinsIndex
         + PinsIndexItem