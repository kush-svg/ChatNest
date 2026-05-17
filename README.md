# ChatNest

A full-stack real-time chat and video calling application built with React, Node.js, Express, MongoDB, and Stream Chat/Video SDK.

## Features

- **Authentication**: JWT-based auth with signup, login, and logout.
- **Onboarding**: Personalized user profiles with avatars and language preferences.
- **Real-time Messaging**: Powered by Stream Chat.
- **Video Calling**: Powered by Stream Video.
- **Friend System**: Send and accept friend requests.
- **Theming**: Dark/Light mode support.

## Tech Stack

- **Frontend**: React, Vite, Tailwind CSS, DaisyUI, Zustand, TanStack Query, Stream SDK.
- **Backend**: Node.js, Express, MongoDB, Mongoose, JWT, Stream SDK.

## Getting Started

### Prerequisites

- Node.js installed on your machine.
- A MongoDB database (local or Atlas).
- A Stream account (get your API keys at [getstream.io](https://getstream.io/)).

### Installation

1. Clone the repository.
2. Install dependencies for the root, backend, and frontend:
   ```bash
   npm run build
   ```
   *(Note: The root `build` script installs all dependencies and builds the frontend.)*

### Environment Variables

Create a `.env` file in the `backend` directory and another in the `frontend` directory.

#### Backend (`backend/.env`):
```env
PORT=5001
MONGO_URI=your_mongodb_uri
STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_api_secret
JWT_SECRET_KEY=your_jwt_secret
NODE_ENV=development
```

#### Frontend (`frontend/.env`):
```env
VITE_STREAM_API_KEY=your_stream_api_key
```

## Deployment

### Vercel (Recommended)

1.  **Push your code to GitHub.**
2.  **Connect to Vercel**: Import your repository into Vercel.
3.  **Environment Variables**: Add the following in the Vercel Dashboard:
    -   `MONGO_URI`: Your MongoDB Atlas URI.
    -   `STREAM_API_KEY`: Your Stream API Key.
    -   `STREAM_API_SECRET`: Your Stream API Secret.
    -   `JWT_SECRET_KEY`: A secure random string.
    -   `NODE_ENV`: `production`
    -   `VERCEL`: `1` (This helps the app know it's on Vercel)
4.  **Build Settings**:
    -   Vercel should automatically detect the `vercel.json` and root `package.json`.
    -   Ensure the root directory is set to the project root.

### Manual Deployment (Render/Railway/Heroku)

1.  Set `NODE_ENV=production`.
2.  Ensure `npm run build` is executed.
3.  Start with `npm start`.

