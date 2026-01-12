# Moctale (Movieist)

Moctale is a full-stack movie review application designed to provide users with a seamless browsing and reviewing experience. Built with a modern, responsive frontend and a robust, scalable backend, it allows users to discover movies, watch trailers, and share their thoughts through reviews.

## 🚀 Features

*   **Movie Browsing:** Explore a curated list of movies with rich details including high-quality posters and backdrops.
*   **Detailed Information:** key movie data.
*   **Media Integration:** Watch movie trailers directly within the application via embedded players.
*   **User Reviews:** a platform for users to write and submit reviews for any movie in the database.
*   **Responsive Design:** Fully optimized interface that works beautifully across desktop, tablet, and mobile devices.
*   **Real-time Data:** Fast and efficient data fetching powered by a RESTful API.

## 🛠 Tech Stack

### Frontend
*   **Framework:** [React v18](https://reactjs.org/)
*   **Styling:** 
    *   [Bootstrap 5](https://getbootstrap.com/) & [React-Bootstrap](https://react-bootstrap.github.io/)
    *   [Material UI (MUI)](https://mui.com/)
    *   [FontAwesome](https://fontawesome.com/) for iconography
*   **State & Networking:** 
    *   Standard React Hooks (`useState`, `useEffect`)
    *   Assessment and data fetching via [Axios](https://axios-http.com/)
*   **routing:** [React Router v6](https://reactrouter.com/)
*   **Media:** [React Player](https://github.com/cookpete/react-player) for video embedding

### Backend
*   **Language:** Java 25
*   **Framework:** [Spring Boot 3.4.1](https://spring.io/projects/spring-boot)
*   **Database:** [MongoDB Atlas](https://www.mongodb.com/atlas/database) (NoSQL)
*   **API:** RESTful endpoints for Movies and Reviews
*   **Build Tool:** Maven

## 🏗 Architecture

The application follows a classic client-server architecture:

1.  **Client (Frontend):** A Single Page Application (SPA) served by React. It consumes JSON data from the backend API and handles all user interactions and rendering.
2.  **Server (Backend):** A Spring Boot application typically running on port `8081`. It exposes REST endpoints (`/api/v1/movies`, `/api/v1/reviews`) and handles business logic.
3.  **Database:** A cloud-hosted MongoDB instance that stores `Movie` and `Review` documents. Relationships are handled via manual references (e.g., storing review IDs in movie documents).
