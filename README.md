# Flow-Docs

Flow-Docs is a real-time collaborative document editing application, similar to Google Docs. It allows multiple users to view and edit documents simultaneously, with changes reflected in real-time across all connected clients.

## Project Structure

This repository contains both the frontend and backend code for the application:

-   **frontend/**: A React application built with `create-react-app`. It uses `Quill` for the rich text editor and `Socket.io-client` for real-time communication.
-   **backend/**: A Node.js and Express server. It uses `Socket.io` for handling real-time events and `Mongoose` for interacting with a MongoDB database to store documents.

## Features

-   **Real-time Collaboration**: Multiple users can edit the same document at the same time.
-   **Rich Text Editing**: Supports formatting like bold, italic, lists, and more via the Quill editor.
-   **Document Persistence**: Documents are saved to a MongoDB database.
-   **Auto-save**: Changes are automatically saved as you type.

## Getting Started

### Prerequisites

-   Node.js installed
-   MongoDB installed and running (or a MongoDB Atlas connection string)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/himanshu1573/Flow-Docs.git
    cd Flow-Docs
    ```

2.  **Setup Frontend:**
    ```bash
    cd frontend
    npm install
    npm start
    ```

3.  **Setup Backend:**
    ```bash
    cd backend
    npm install
    npm start
    ```

## Tech Stack

-   **Frontend**: React, Quill, Socket.io-client
-   **Backend**: Node.js, Express, Socket.io, Mongoose, MongoDB
