# Social Media App

This is a social media application built with React.js. It provides features for user registration, login, creating posts, a real-time chat messenger, and user profiles.

## Features

*   **Authentication:** Users can register for a new account and log in.
*   **User Profiles:** View and customize user profiles.
*   **Feed:** A central feed to view posts from other users.
*   **Create Posts:** Share your thoughts and images.
*   **Real-time Chat:** Integrated messenger to chat with friends.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Node.js and npm (or yarn)

### Installation

1.  Clone the repo:
    ```sh
    git clone https://github.com/your_username/SocialMediaApp-master.git
    ```
2.  Install NPM packages:
    ```sh
    npm install
    ```

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.<br />
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br />
You will also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.

### `npm run build`

Builds the app for production to the `build` folder.

## Folder Structure

```
SocialMediaApp-master/
├── public/         # Public assets and index.html
├── src/            # Main source code
│   ├── apiCalls.js # API request functions
│   ├── components/ # Reusable React components
│   ├── context/    # React context for state management
│   ├── pages/      # Top-level page components
│   └── App.js      # Main application component
├── package.json    # Project dependencies and scripts
└── README.md
```

## Technologies Used

*   React.js
*   Material UI
*   React Router
*   Axios
*   Socket.io-client
*   Timeago.js

## Proxy Configuration

The application is configured to proxy API requests to `http://localhost:8800/api` in development.
