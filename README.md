# Image Caption Generator

A full stack deep learning web application that automatically generates descriptive natural language captions for uploaded images. Built with a React frontend, a Node.js and Express authentication backend, MongoDB storage, and a Python deep learning inference server, this project is maintained by Noble Singh.

## Key Features

* Automated image caption generation powered by a deep learning vision and sequence model
* User registration, login, and JWT based session authentication
* Responsive React web interface for uploading images and viewing generated captions
* Persistent caption history and user management backed by MongoDB

## Architecture and Tech Stack

* **Frontend:** React, CSS3, JavaScript
* **Backend API:** Node.js, Express.js, Mongoose, JSON Web Tokens
* **Database:** MongoDB
* **ML Inference Server:** Python

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/NobleSingh/VisionScribe-AI.git
   cd VisionScribe-AI
   ```
2. Install dependencies for the backend and frontend:
   ```bash
   cd backend
   npm install
   cd ../frontend
   npm install
   ```
3. Configure your MongoDB connection string and `JWT_SECRET` environment variable in the backend, then start the backend, ML server, and React frontend.

## Author

**Noble Singh**
Computer Engineering Graduate, Guru Nanak Dev University, Amritsar
* GitHub: [NobleSingh](https://github.com/NobleSingh)
* LinkedIn: [Noble Singh](https://www.linkedin.com/in/noble-singh-6248aa295)
* Email: noblesingh2003@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
