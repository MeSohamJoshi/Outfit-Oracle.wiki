# Architecture Diagrams

## Context Diagram (C4 - Level 1)

![Context Diagram](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Context%20Diagram.png)

**Diagram Explanation:**

The figure indicates the high-level architecture of the Outfit Oracle system, illustrating how components of the system interact with one another.

* User interacts with the Outfit Oracle Web App on which they execute actions such as adding clothes to their wardrobe, viewing history of outfits, and receiving suggestions.
* Web App interacts with the Backend API (Node.js/Express) to execute user requests.
* Database (MongoDB) stores and retrieves user wardrobe information, outfit history, and preferences.
* The backend calls the Weather API to retrieve real-time weather information, enhancing outfit suggestions according to climatic conditions.
* The AI Recommendation Engine takes in information about the user wardrobe, historical outfit data, and weather data and outputs personalized outfit recommendations.
* The AI Model interprets user behavior, fine-tuning recommendation precision with time.
* Admin & IT Support monitor system security, system performance, and user management for a smooth user experience.

This design offers a scalable, efficient, and AI-driven wardrobe management system with high performance and security.

## Container Diagram (C4 - Level 2)

![Container Diagram](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Container%20Diagram.png)

**Diagram Explanation:**

This Container Diagram shows the internal and external components of the Outfit Oracle system and how they collaborate.

**Internal Components (Inside the Box - Outfit Oracle System)**

**Web App (React.js)**
* Manages user interface (UI).
* Makes API requests to the Backend API to manage user interactions like adding wardrobe items and getting outfit suggestions.

**Backend API (Node.js/Express)**
* Manages business logic, user authentication, and AI and external service integration.
* Handles requests from the Web App, communicates with the database, and retrieves recommendations from the AI Recommendation Engine.

**Database (MongoDB)**
* Holds user wardrobe information, outfit history, and fashion preferences.
* Performs CRUD (Create, Read, Update, Delete) operations as directed by the Backend API.

**AI Recommendation Engine (Flask)**
* Implements machine learning concepts on user wardrobe information and outfit history.
* Generates outfit recommendations based on user interaction history and weather.

**External Components (Outside the Box)**

**User**
* Interacts with the Web App for wardrobe management and outfit recommendation.

**Admin & IT Support**
* Manages performance, security, and user administration for seamless functioning.

**Weather API**
* Gives real-time weather information to further personalize outfit suggestions based on weather conditions.

**AI Model**
* Collaborates with user behavior pattern training in real time to enhance recommendation quality over time.
* Coordinates with the AI Recommendation Engine to optimize outfit suggestions.

## Legend / Key

* **Arrows**: Show which way data flows (AI processing, database searches, API requests).
* **Boxes**: Show external services (outside the box) and system components (within the boundary).
