component organization:
+ root
    + app 
        + navbar
        + main components 
        + footer 

routes to render components:

+ /
   + Splash
+ /login
   + SessionForm
+ /signup
   + SessionForm
+ /users/:userID
   + ProfileComponent 
+ /users/boards
   + 
+  /users/pins 
   +
+ /boards
    + BoardIndex
       + BoardIndexItem
+ /boards/pins
    + PinsIndex
        + PinsIndexItem