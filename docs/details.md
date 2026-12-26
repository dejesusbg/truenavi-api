# Everything the API can do

[Back to the README](../README.md)

The base URL for all API endpoints is `/api`.

### Auth
- `POST /auth/register`: Create an admin.
- `POST /auth/login`: Sign in as an admin, and get a token.
- `GET /auth/logout`: Always says yes. To sign out, forget the token.

### Admins
- `GET /admin`: Get all admins (needs a token).
- `PUT /admin/:id`: Update an admin (needs a token).
- `DELETE /admin/:id`: Delete an admin (needs a token).

### Nodes (places)
- `GET /nodes`: Get all nodes.
- `GET /nodes/:id`: Get a single node (needs a token).
- `POST /nodes`: Create a new node (needs a token).
- `PUT /nodes/:id`: Update a node (needs a token).
- `DELETE /nodes/:id`: Delete a node (needs a token).
- `GET /nodes/radius/:lat/:lng/:distance`: Get nodes within a certain radius.

### Edges (paths)
- `GET /edges`: Get all edges (needs a token).
- `GET /edges/:id`: Get a single edge (needs a token).
- `POST /edges`: Create a new edge (needs a token).
- `PUT /edges/:id`: Update an edge (needs a token).
- `DELETE /edges/:id`: Delete an edge (needs a token).
- `GET /edges/node/:nodeId`: Get all edges connected to a node (needs a token).

### Preferences
These need a `device-id` header, which is any text that identifies the phone.

- `GET /preferences`: Get the settings of a phone.
- `PUT /preferences`: Change the settings of a phone.

### Routes
- `GET /routes/:startNodeId/:endNodeId`: Get the shortest way between two places.

To use the ones that need a token, send it in a header: `Authorization: Bearer <token>`.

## How it finds the way

It uses Dijkstra's algorithm over the places and paths in the database. When you save a path, it measures its length from the coordinates of the two places.
