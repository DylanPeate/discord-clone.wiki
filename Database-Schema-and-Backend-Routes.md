# Database Schema
![image](https://user-images.githubusercontent.com/96932019/177425737-9ecbe854-d445-45b6-b335-3d7850d9a582.png)
> [Link to DB diagram](https://drawsql.app/busy-bee-s/diagrams/discord-clone#)
***
# Backend Routes
### Users:
* `GET /api/userId`
  * Returns user profile

### Sessions:
* `GET /api/auth/`
  * Returns info about logged-in user
* `POST /api/auth/signup`
  * Signs a new user up
* `POST /api/auth/login`
  * Logs in a user
* `DELETE /api/auth/`
  * Logs out a user

### Channels:
*`GET /api/channelId`
  * Gets channel
*`POST /api/channels`
  * Creates channel
*`DELETE /api/channelId`
  * Deletes channel

### Server:
* `GET /api/serverId`
  * Gets server
* `POST /api/server`
  * Creates server
* `DELETE /api/serverId`
  * Deletes server

