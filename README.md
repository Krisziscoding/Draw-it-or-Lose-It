# Draw-it-or-Lose-It
A web-based multiplayer version of the classic 1980s television game show Win, Lose or Draw. Key difference from the original format: This application programmatically generates images for all players to guess simultaneously in a synchronized, real-time environment.

# Technical Features
The game uses the GameService class to employ a singleton pattern that ensures only one game instance exists in the memory, this acts like a centralized authority for all sessions.

There is an inheritance hierarchy where a base Entity class provides the standardized framework for generating unique IDs and names for all inherited objects like Game, Team, and Player.

The Principle of Data Encapsulation is employed to protect sensitive game state data through private members that restict access to controlled public methods.

The Princible of Abstraction is employed by leveraging the Entity class as an abstract representation that manages diverse object types through a defined naming convention.

# System Architecture
The game will utilize WebSockets and HTML5 Canvas to maintain bi-directional, real-time networking across various platforms. The game is designed to run in any modern web browser, including mobile browsers, without requiring native appliction development.

# Deployment & Infrastructure
A Linux-based server environment that leverages industry-standard scalability and security.

OS: Linux (Monolithic kernel)
Containerization: Docker (for modular scaling and management)
Storage: RDBMS for persistent entity data and AWS S3 for assets
Security: SSL/TLS encryption for all WebSocket traffic

# Known Constraints
Latency: Real-time synchronization is subject to network caps in distributed web environments.
Memory Volatility: To ensure performance, sessions will be hosted on the server RAM. This means that interruptions can result in session data loss.
Standardization: Strict reliance on the Entity base class requires high scalability in ID generation during initial development.
