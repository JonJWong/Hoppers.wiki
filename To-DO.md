## Demo user creds:
  - username: coolguy123
  - email: verycoolemail@mail.com
  - password: hoppers123

# To-Do:

## Frontend / Event page
  - Inbox receives user messages `( dispatch an action to fetch the user )` new action new thunk `(sessionApiReducer => RECEIVE_USER)`
  - Only render event in profile if user is an attendee, or owner of private event
  - For the inbox, just display messages, and inside the message will be a view button => on the event show, if you join you join, if you 
      don't it doesn't matter. delete message button on the inbox.
    - If you want one-time use just add a "accepted" key, and if it's true

  - invites sent from event show, all it does is directly inject a message in the recipient's messages key
    - Form that you can input a username, and also input a message
    - `"User not found" OR "Invite Sent Successfully"`
    - If message is empty, default message

  - Update event forms to have a checkbox + state for private bool

## Backend / Functionality:
  - EVENT
    - Invitees (who has been invited)
      - `[ { username: username, _id: _id }, { username: username, _id: _id }, { username: username, _id: _id } ]`
    - Private bool (show whether or not the event is private)

  - USER
    - INBOX
      - MESSAGES
        - Only received messages in inbox
          - `[{ eventId: eventId, eventName: eventName, message: message, senderUsername: senderUsername }]`
          - If message is blank, we can have a default message `You've been invited to join ${eventName}`

## GIT RULES:

Make a branch when you're working.

PLEASE DO NOT PUSH WITHOUT TELLING US. DO NOT TOUCH MAIN.

All merges need to be approved via pull request.

If you can, squash your commits.

If you work after hours, submit a pull request and wait for the entire team to see the changes.