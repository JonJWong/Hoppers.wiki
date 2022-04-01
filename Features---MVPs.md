Core : 

### 1 MVP
 - CRUD for user Auth

### 3 MVPs
 - Events, state would be like an object with two keys
    - users are participants
    - timeframe of event (total time)
    - 1) an array of POIs, that would be an ordered list of locations to go
      - POIs would be managed by index, since this is an ordered list
      - 2) POIs themselves are objects
        - name
        - coords (lat, lng)
        - picture(s)
        - timeframe to spend at the POI (slice of time)
    - owner
    - 3) threads, would be another object (list of comments tied to event)
      (would be general discussion or comments/feedback on the event)
      - thread id
      - and the contents of the comment

### Public events

Will be shown on splash page, maybe with a map for each of them to show the route that is going
  - Join on a click of a button, and link will be made.
    - button might be part of a form, with just submit that takes the clicker's ID and attaches that to the participant list

#
## Bonus:
  - events can be public/private

### Private events

If the event is private
  - owners can invite other users to the event
    - invitees can accept/deny requests via inbox