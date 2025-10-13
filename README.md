# TrueNavi API

This is the backend API for [TrueNavi](https://github.com/dejesusbg/truenavi), a voice-controlled navigation app to assist visually impaired users in navigating urban environments.

## Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/dejesusbg/truenavi-api.git
   ```
2. Navigate to the project directory:
   ```sh
   cd truenavi-api
   ```
3. Install the dependencies:
   ```sh
   npm install
   ```

## Usage
1. Build the project:
   ```sh
   npm run build
   ```
2. Start the server:
   ```sh
   npm start
   ```
3. For development, you can use `nodemon` to automatically restart the server on file changes:
   ```sh
   npm run dev
   ```

## API Endpoints
The base URL for all API endpoints is `/api`.

### Auth
- `POST /auth/register`: Register a new user.
- `POST /auth/login`: Login a user.
- `GET /auth/logout`: Logout a user.

### Admin
- `GET /admin`: Get all admins (protected).
- `PUT /admin/:id`: Update an admin (protected).
- `DELETE /admin/:id`: Delete an admin (protected).

### Nodes
- `GET /nodes`: Get all nodes.
- `GET /nodes/:id`: Get a single node (protected).
- `POST /nodes`: Create a new node (protected).
- `PUT /nodes/:id`: Update a node (protected).
- `DELETE /nodes/:id`: Delete a node (protected).
- `GET /nodes/radius/:lat/:lng/:distance`: Get nodes within a certain radius.

### Edges
- `GET /edges`: Get all edges (protected).
- `GET /edges/:id`: Get a single edge (protected).
- `POST /edges`: Create a new edge (protected).
- `PUT /edges/:id`: Update an edge (protected).
- `DELETE /edges/:id`: Delete an edge (protected).
- `GET /edges/node/:nodeId`: Get all edges connected to a node (protected).

### Preferences
- `GET /preferences`: Get user preferences.
- `PUT /preferences`: Update user preferences.

### Routes
- `GET /routes/:startNodeId/:endNodeId`: Calculate a route between two nodes.
## Technologies Used
- **Node.js**: A JavaScript runtime built on Chrome's V8 JavaScript engine.
- **Express**: A minimal and flexible Node.js web application framework.
- **MongoDB**: A NoSQL document-oriented database.
- **TypeScript**: A typed superset of JavaScript that compiles to plain JavaScript.
- **Docker**: A platform for developing, shipping, and running applications in containers.

## Docker
You can also run this application using Docker.

1. Make sure you have Docker Compose installed.
2. Run the following command to start the application and the MongoDB database:
   ```sh
   docker-compose up
   ```
3. To run in detached mode:
   ```sh
   docker-compose up -d
   ```
4. To stop the services:
    ```sh
    docker-compose down
    ```
