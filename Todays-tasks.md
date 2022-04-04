MANDATORY:

Splash page
  - hello and welcome
  - prompt to login
    - switch between login and signup, as well as a demo user set up

Forms
  - login and signup forms
  - both form should access to the demo user
  
Demo user creds:
  - username: coolguy123
  - email: verycoolemail@mail.com
  - password: hoppers123

Backend changes:
  - make sure the code is clean of twitter, we are hoppers

After that stuff:

Frontend / Event page
  - Create and Delete
  - Map container, ability to add markers, and having those markers be accessed within the component (benchBNB)

Backend / Functionality:
  - Event schema, event validations
    - Event schema must have comments, users, threads, and event info
    - Some will be references, some will contain raw info
    - If we are going to jank, we can put the threads and comments into the event (not preferred)
    - THREADS ARE NOT THE GROUP CHAT
      - far far future we can have a button that accesses the live chat lounge and that will be totally independent of everything else
  - Event routes : POST, GET, DELETE for now
    - Once we finish the frontend functionality with markers and routes, we can add in
      - PATCH

Super reach goals
  - styling

GIT RULES:

Make a branch when you're working.
PLEASE DO NOT PUSH WITHOUT TELLING US. DO NOT TOUCH MAIN.
All merges need to be approved via pull request.
If you can, squash your commits (super bonus).