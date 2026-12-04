# HTTP API Application

This application demonstrates working with the HTTP protocol in a mobile/web interface using Ionic components.

## Functionality Description
- **Getting a code**: Sends a GET request to a specified URL with the parameters `user` and `timestamp`. The received base64 token is then decoded.
- **Sending a code**: Sends a POST request with the header `Authorization: Bearer <token>` and displays the final message from the server.
- **Joke**: Automatically loads and displays a random joke from an external API on startup.
