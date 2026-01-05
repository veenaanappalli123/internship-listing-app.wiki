The project is divided into three main parts.”
Frontend
“The frontend is built using HTML, CSS, and JavaScript. It handles the user interface and integrates the YouTube IFrame API.”
Backend
“The backend uses FastAPI. It manages rooms and handles WebSocket connections.”
Communication
“We use REST APIs for room creation and WebSockets for real-time video synchronization and chat.”

In our project, the frontend uses APIs to request room creation and send playback events to the backend.”

Why WebSockets? 
“WebSockets allow continuous two-way communication. Unlike normal HTTP requests, they don’t close after one response.”
“This is important because video synchronization requires instant updates.”

“We faced WebSocket connection issues initially due to port mismatches, which we fixed by aligning frontend and backend configurations.”
“We also handled browser restrictions while embedding YouTube videos using the official IFrame API.”

We maintained detailed technical documentation covering architecture, API design, synchronization logic, and setup steps.”
“This makes the project easy to understand, run, and extend.”


**The project uses event-driven, asynchronous, real-time client–server programming with WebSockets.**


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
