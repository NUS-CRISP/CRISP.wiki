## Setup (Docker)

1. **Clone the Repository**: Clone the Repository to your local machine:
    ```bash
    git clone https://github.com/NUS-CRISP/CRISP.git
    ```

2. **Environment Setup**: Set up your .env.production files. Check [home](https://github.com/NUS-CRISP/CRISP/wiki) for more details.

3. Build and run application using docker.
    ```bash
    docker-compose up --build -d
    ```

4. Stop the application using docker.
    ```bash
    docker-compose down
    ```

## Setup (Non Docker)

1. **Clone the Repository**: Clone the Repository to your local machine:
    ```bash
    git clone https://github.com/NUS-CRISP/CRISP.git
    ```

3. **Install Dependencies**: Navigate to both the frontend and backend directories and install the necessary packages using npm
    ```bash
    cd CRISP/multi-git-dashboard
    npm install

    cd ../backend
    npm install
    ```

4. **Environment Setup**: Set up your .env.production files. Check [home](https://github.com/NUS-CRISP/CRISP/wiki) for more details.

5. **Run the Development Servers**: For the frontend and backend, run the development servers:
    ```bash
    // For multi-git-dashboard
    npm start

    // For backend
    npm start
    ```
