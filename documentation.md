The project uses event-driven, asynchronous, real-time client–server programming with WebSockets.


The project follows a client–server architecture
Frontend = client (browser)
Backend = server (FastAPI)
They communicate over the network

The application is built using event-driven programming
The system reacts to events:
Play button clicked
Pause button clicked
Message received
WebSocket message received
“Instead of running code continuously, actions are triggered by events

We used asynchronous programming
Why?because we wanted to use these
WebSockets
FastAPI async functions
Non-blocking communication
The server can handle multiple users without waiting for one request to finish

Communication is message-based using JSON.”
{ type: "play", time: 12.4 }
{ type: "chat", message: "Hello" }


We integrated third-party APIs.”
Specifically:
YouTube IFrame API
Browser WebSocket API
Explain:
“APIs allowed us to control video playback programmatically


The backend maintains shared state for each room
That includes:
Current video
Timestamp
Play/pause state
