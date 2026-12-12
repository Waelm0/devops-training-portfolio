# Scalable Python Web Application with MariaDB and Traefik

This project demonstrates a scalable Python web application that saves user input to a MariaDB database. The application is designed to run in Docker containers, with Traefik as the load balancer for dynamic service discovery and routing.

---

## Table of Contents

1. [Application Overview](#application-overview)
2. [Application Code](#application-code)
3. [Database Schema and Tables](#database-schema-and-tables)
4. [Deployment Design](#deployment-design)
5. [Why Traefik?](#why-traefik)
6. [Building and Running the Application](#building-and-running-the-application)

---

## Application Overview

The application is a simple web form that allows users to submit:
- **Name**
- **Comment**
- A dynamic table of numbers (two columns for numbers and their multiplication).

The application:
1. Generates a unique session ID and timestamp for each submission.
2. Saves the data to a MariaDB database.
3. Displays the submitted numbers and their multiplications in a results table.

---

## Application Code

The application is built using **Flask**, a lightweight Python web framework. Key components include:
- **`app.py`**: The main application code that handles form submission, database interaction, and rendering HTML templates.
- **`wait-for-db.py`**: A script that waits for the MariaDB database to be ready before starting the application.
- **`Dockerfile`**: Builds the Python application container.
- **`requirements.txt`**: Lists Python dependencies (Flask, Werkzeug, mysql-connector-python).

---

## Database Schema and Tables

The MariaDB database contains two tables:

### 1. **`sessions` Table**
Stores session metadata:
- `session_id` (Primary Key): Unique identifier for each session.
- `timestamp`: Timestamp of the session.
- `container_name`: Name of the container handling the request.
- `comment`: User-provided comment.

### 2. **`session_data` Table**
Stores the numbers and their multiplications for each session:
- `id` (Primary Key): Auto-incrementing ID.
- `session_id` (Foreign Key): References the `sessions` table.
- `number1`: First number.
- `number2`: Second number.
- `multiplication`: Result of multiplying `number1` and `number2`.

### Connecting to MariaDB

To connect to the MariaDB database:
1. Access the `db` container:
   ```bash
   docker-compose exec db bash
   ```
2. Connect to MariaDB:
    ```bash
    mysql -u root -p
    ```
    Use the password `password`.
3. Switch to the mydatabase database:
    ```sql
    USE mydatabase;
    ```
#### Example Queries

1. View All Sessions:

    ```sql
    SELECT * FROM sessions;
    ```
2. View Data for a Specific Session:
    ```sql
    SELECT * FROM session_data WHERE session_id = 'your_session_id';
    ```

## Deployment Design

The application is deployed using Docker Compose with the following components:

1. web Service:
    - Runs the Python web application.
    - Scales horizontally to handle increased traffic.
2. db Service:
    - Runs MariaDB for data storage.
    - Persists data to a local directory (./db-data).
3. traefik Service:
    - Acts as a reverse proxy and load balancer.
    - Automatically discovers and routes traffic to the web containers.

## Why Traefik?

Traefik was chosen over Nginx for the following reasons:

1. Dynamic Service Discovery:
    - Traefik automatically detects new containers and updates its routing configuration.
    - No manual updates to the load balancer configuration are required when scaling the web service.
2. Native Docker Integration:
    - Traefik natively integrates with Docker, making it easier to manage routing and load balancing in a dynamic environment.
3. Real-Time Dashboard:
    - Traefik provides a real-time dashboard for monitoring and debugging.
4. Simplicity:
    - Traefik simplifies the deployment process by eliminating the need for custom scripts to update the load balancer configuration.

## Building and Running the Application

#### **Using docker-compose:**

```bash
docker-compose up --build -d
```
To Access the application, open your browser and go to `http://localhost:8888`.

To Access the Traefik Dashboard, open your browser and go to `http://localhost:8889`.

**Scale Up:** Increase the number of web containers:
```bash
docker-compose up --scale web=4
```
**Scale Down:** Decrease the number of web containers:
```bash
docker-compose up --scale web=2
```

#### **Using Docker Swarm**

To deploy the application in Docker Swarm mode:

1. Initialize Docker Swarm:
    ```bash
    docker swarm init
    ```
2. Deploy the Stack:
    ```bash
    docker stack deploy -c docker-compose.yml webapp
    ```
3. Scale the web Service:
    ```bash
    docker service scale webapp_web=3
    ```
4. Monitor the Services:
    Use the following command to monitor the services:
    ```bash
    docker service ls
    ```
