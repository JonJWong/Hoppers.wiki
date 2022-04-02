## 1) Set up the DB
  - Set up initial server
  - First test routes up and running
    - For all actions
  - Connect database to server

## 2) Flesh out the actions, and set up the first components
  - Just get something on the screen, maybe set out the layout for the homepage
    - Once a general layout is achieved, we can start looking into the order of components

## 3) User Auth
  - After we can get something displayed, we can get forms up and running
    - This will allow us to implement the user auth cycle
    - Backend user auth will be pretty straightforward
  - We'll also be bootstrapping the user to the window to maintain login and session

## 4) Build Events
  - We'll start by just making post requests, that will generate objects of the desired shape
    - With that shape we'll start implementing the crucial components first
      - Event index, to show all events, and then maybe an event show page
    - Add map here and refer to step 5

## 5) Map Integration
  - Display map on event page, event form will have user input coordinates that get set to map center
  - After the map is set, there will be options to add or remove POIs
    - This will manifest in forms, there will be coordinates
      - We can allow users to click on the map to establish a point, and that can be labeled
      - This is just in case the POI is not available on places, such as just hanging out in an area in the park
    - With the places API, users can select the center of a search, where 20 markers (default) will appear
      - The user can select marker to add to POI list, via `onClick` listener (pushes coords and info to POI list)
      - This could be changed so that the user will select from a list instead, could be implemented in it's own component
        - POIs would be passed in as props
      - POI list exists in backend, response would return that added POI, to be added to redux state under the appropriate event

## 6) Comments / Posts / User to user interaction
  - On the main event page, there can be threads where users will interact with each other
    - These threads can be replied to by participants of the event
  - Auto-gen post-event thread once the event has been completed
