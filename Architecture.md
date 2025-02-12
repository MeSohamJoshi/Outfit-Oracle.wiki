## Overview
> Outfit Oracle is a closet management system that leverages AI to assist users in managing apparel, tracking outfits, and providing personalized outfit suggestions based on weather, history, and personal taste. The project combines data analytics, AI, and cloud infrastructure to provide an intelligent and smooth closet assistant. 
>
> The system provides efficiency, accessibility, and ease by enabling users to build a digital wardrobe, streamline outfit planning, and minimize decision fatigue using AI-powered suggestions.

## Technology Stack

### Languages
> * **Frontend:** JavaScript, React.js
> * **Backend:** Node.js with Express.js
> * **Database:** MongoDB (NoSQL)
> * **AI Services:** Python (Flask, TensorFlow/Scikit-Learn)

### Tools
> * **Version Control:** GitHub
> * **CI/CD Pipelines:** GitHub Actions
> * **Testing Frameworks**: Jest, Mocha, Cypress, Selenium
> * **Containerization:** Docker (Planned)
> * **Monitoring & Logs:** AWS CloudWatch / Datadog

### Infrastructure
> * **Hosting:** AWS Lambda (Serverless), Firebase Hosting (Frontend)
> * **Database Management:** MongoDB Atlas
> * **External APIs:** OpenWeatherMap API for weather-based dressing suggestions

## Solution Design

### Context View
> The architecture is composed of:
>
> * User Interface (React.js Web App) – The user interacts with the system using a simple web interface.
> * Backend API (Node.js/Express.js) – Manages business logic, authentication, and data processing.
> * Database (MongoDB) – Retains wardrobe information, outfit history, and AI-driven recommendations.
> * AI Recommendation Engine (Flask/Python) – Processes user behavior and outfit trends to deliver personalized suggestions.
> * Weather API – Offers current weather information for weather-conscious outfit suggestions.
> * Admin & IT Support Panel – Provides performance monitoring, user management, and security management.
>
> ![Context Diagram](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Context%20Diagram.png)


### Container View
> Modular, Containerized Architecture for Scalability and Reliability:
>
> * Frontend (React.js SPA) – Makes backend API calls for data processing.
> * Backend (Node.js + Express.js) – Handles API endpoints and processes business logic.
> * Database (MongoDB Atlas) – Houses structured wardrobe and outfit information.
> * AI Microservices (Flask/Python) – AI models process user behavior and create recommendations.
> * External Services (Weather API, Cloud Storage) – Added for extra data and storage.
>
> ![Container Diagram](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Container%20Diagram.png)

### Non-functional Requirements
> The system adheres to performance, scalability, and security best practices:
>
> * **Scalability:** Employs serverless architecture (AWS Lambda, Firebase) to handle dynamic loads.
> * **Security:** Employs JWT authentication, role-based access, and database encryption.
> * **Performance:** Optimized API response times and AI processing times.
> * **User Experience:** Responsive web UI with real-time updates.
> * **Maintainability:** Uses modular microservices for simple future extension.

## Assumptions
> * Users will frequently update their digital wardrobe for accurate recommendations.
> * AI recommendations will improve with additional data received.
> * The application will primarily be accessed via web browsers, with mobile apps to be created in subsequent versions.
> * Scaling and performance optimizations will be handled dynamically by cloud services.

---
### Navigation
- [Home](Home)
- [Technology Stack](#technology-stack)
- [Solution Design](#solution-design)
- [Non-functional Requirements](#non-functional-requirements)
- [Assumptions](#assumptions)