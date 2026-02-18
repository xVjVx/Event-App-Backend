# Event App Backend - Backend API

This repository contains the Backend API for the University Events Manager application. Built with **Golang** and **MongoDB**, this service handles data persistence, user authentication, and the business logic for viewing and rating university events (Workshops, Parties, Congresses, etc.).

## 🔗 Frontend Repository

This backend allows the mobile/web interface to function. The frontend source code can be found here:
> **[ProjetoProgramacaoWeb-Front](https://github.com/Martsnake/ProjetoProgramacaoWeb-Front)**

## 🚀 Key Features

* **User Authentication:** Secure Sign-up and Login functionalities (JWT Authentication).
* **Event Management:** Centralized database of all university events.
* **Rating System:** Logic allowing users to rate and review events they attended.
* **Event Categories:** Support for various types of events including Workshops, Parties, and Congresses.
* **RESTful API:** clear endpoints for data consumption by the frontend.

## 🛠️ Tech Stack

* **Language:** Go (Golang)
* **Database:** MongoDB

## ⚙️ Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

* [Go](https://go.dev/dl/) (Version 1.18 or higher recommended)
* [MongoDB](https://www.mongodb.com/try/download/community) (Running locally or via Atlas)
* Git

### Installation & Running

1.  **Clone the repository**
    ```bash
    git clone <YOUR_BACKEND_REPO_URL>
    cd <YOUR_PROJECT_FOLDER>
    ```

2.  **Start the Application**
    Run the following command to build the images and start the containers (Backend + MongoDB):

    ```bash
    docker-compose up --build
    ```

    *Use `docker-compose up -d` if you want to run it in the background.*

3.  **Access the API**
    Once the containers are running, the API will be available at:
    `http://localhost:5000` (Or the port defined in your docker-compose file)