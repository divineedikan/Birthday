# Study Connect App

Study Connect is a web application designed to facilitate collaborative learning and study sessions among users. This project consists of a frontend built with Next.js and a backend powered by Node.js and Express.

## Project Structure

The project is organized into three main directories:

- **frontend**: Contains the client-side application built with Next.js.
- **backend**: Contains the server-side application built with Node.js and Express.
- **shared**: Contains shared utilities and validation schemas.

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm (version 6 or higher)
- Docker (for running the application in containers)

### Installation

1. Clone the repository:

   ```
   git clone <repository-url>
   cd study-connect-app
   ```

2. Install dependencies for the frontend:

   ```
   cd frontend
   npm install
   ```

3. Install dependencies for the backend:

   ```
   cd ../backend
   npm install
   ```

4. (Optional) Install dependencies for shared utilities:

   ```
   cd ../shared
   npm install
   ```

### Running the Application

You can run the frontend and backend applications separately or use Docker Compose to run them together.

#### Running Frontend

1. Navigate to the frontend directory:

   ```
   cd frontend
   ```

2. Start the development server:

   ```
   npm run dev
   ```

#### Running Backend

1. Navigate to the backend directory:

   ```
   cd ../backend
   ```

2. Start the server:

   ```
   npm run start
   ```

#### Running with Docker Compose

To run the entire application using Docker Compose, execute the following command from the root directory:

```
docker-compose up
```

### Environment Variables

Create a `.env` file in the root directory based on the `.env.example` file provided. Update the variables as necessary for your environment.

### Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or bug fixes.

### License

This project is licensed under the MIT License. See the LICENSE file for more details.