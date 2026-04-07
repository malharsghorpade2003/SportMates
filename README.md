# Sport Buddy

Sport Buddy is a MERN stack web application that helps users find and create sports match listings, join events, and chat with other participants in real time.

It is built for people who want to quickly find nearby players for sports like cricket, football, badminton, tennis, and more.

## Features

- User registration and login
- Google OAuth login
- Create sports event listings
- View all available listings
- Search listings by sport or location
- Join or leave a listing
- Real-time chat inside each listing
- Protected routes for authenticated users
- Responsive UI with Tailwind CSS

## Tech Stack

**Frontend**
- React
- React Router
- Axios
- Tailwind CSS
- Socket.io client

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT authentication
- bcryptjs
- Socket.io

## Project Structure

```bash
SportBuddy/
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context.js
│   │   ├── reducer.js
│   │   └── index.js
│   └── public/
├── .env
└── README.md
```
## Screenshots

### Home Page
![Home Page](screenshots/homepage.png)

### Login Page
![Login Page](screenshots/login.png)

### Register Page
![Register Page](screenshots/register.png)

### Create Listing
![Create Listing](screenshots/listing1.png)

### Select Location
![Select Location](screenshots/listing2.png)

### Select Sport
![Select Sport](screenshots/listing3.png)

### Listing Details Page
![Listing Details](screenshots/listing4.png)

### Live Chat Feature
![Chat](screenshots/chat.png)