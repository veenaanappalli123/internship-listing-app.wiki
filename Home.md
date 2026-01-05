Welcome the work flow goes like this......

When someone clicks Create Room, the backend:
Generates a unique room ID
Creates a space in memory for that room
Prepares it to store:
which video is playing
where the video is paused
who is connected
📌 
“The backend creates a shared space where multiple people can watch the same video together.”


When someone opens the site and joins a room:
A WebSocket connection is opened
The backend remembers that connection
Now that user is “inside the room”
📌 
“The backend knows who is currently watching together.”


When someone opens the site and joins a room:
A WebSocket connection is opened
The backend remembers that connection
Now that user is “inside the room”
📌 
“The backend knows who is currently watching together.”


How WebSockets fit into this (human)
Normal websites:
You ask
Server replies
Connection closes
This app:
The connection stays open
Server and browser talk continuously
Messages move instantly
📌 
“WebSockets allow the backend and browser to stay connected, so updates happen in real time.”



For learning and demos, storing data in memory keeps the system simple and fast.

If a user:
closes the tab
loses internet
The backend:
removes them from the room
deletes the room if nobody is left
📌
“The backend cleans up automatically when people leave.”



The backend creates rooms and keeps track of users using WebSockets. When a user performs an action like play, pause, or selecting a video, that action is sent to the backend. The backend then broadcasts the same action to all users in the same room, ensuring everyone stays synchronized.”



Why isn’t this production-ready?
Data is stored only in memory
No login system
No database
Runs on a single server
📌 Why we used it anyway:
“The goal was to understand real-time synchronization and WebSocket communication, not to build a commercial platform.”



