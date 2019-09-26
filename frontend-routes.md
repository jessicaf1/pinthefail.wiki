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
   + BoardIndex

+ /users/:userID
   + ProfileComponent 

+ /users/boards
   + UserBoards

+ users/boards/boardId
   + BoardShow

+  /users/pins 
   

+ /boards
     +BoardIndex
          +BoardIndexItem

+ /boards/:boardID
       + BoardShow

+ /boards/pins
    + PinsIndex
         +PinsIndexItem