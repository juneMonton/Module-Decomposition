## Description

Built and deployed a real-time chat application using Express and Socket.IO. Users can send messages, view chat history, and receive new messages instantly without refreshing the page. The frontend and backend are deployed separately and communicate over a WebSocket connection.

## Changelist

- Created Express backend with Socket.IO support
- Implemented real-time messaging between connected users
- Added chat history for newly connected users
- Added username persistence using localStorage
- Added online user counter
- Added join announcements for users entering the chat
- Added message timestamps
- Added Enter-to-send functionality, with Shift+Enter for a new line
- Added auto-scroll to latest message
- Added own-message highlighting to distinguish sent from received
- Styled chat interface with responsive CSS
- Configured CORS and Express middleware
- Added a /health endpoint for deployment health checks
- Capped chat history at 200 messages and message length at 500 characters
- Re-sent the username on reconnect so messages keep the correct author
- Moved the backend URL into config.js so the frontend can be hosted separately
- Added .gitignore and removed node_modules from version control
- Added netlify.toml and render.yaml to configure both deployments
- Deployed the frontend on Netlify and the backend on Render

## Deployed Links

Deployed FrontEnd - https://june-chat-app.netlify.app

Deployed BackEnd - https://world-chat-backend-zlha.onrender.com

## Notes

- Messages are stored in memory, so the chat history resets when the backend restarts.
- The backend sleeps after 15 minutes of inactivity on the free hosting tier, so the first load can take up to a minute to wake it.
