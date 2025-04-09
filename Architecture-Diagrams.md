# Architecture Diagrams

## Context Diagram (C4 - Level 1)

![Context Diagram](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Context%20Diagram.drawio.png)

**Diagram Explanation:**

The figure indicates the high-level architecture of the Outfit Oracle system, illustrating how components of the system interact with one another.

* User interacts with the Outfit Oracle Web App on which they execute actions such as adding clothes to their wardrobe, viewing history of outfits, and receiving suggestions.
* Web App interacts with the Backend API (Node.js/Express) to execute user requests.
* The backend calls the Weather API to retrieve real-time weather information, enhancing outfit suggestions according to climatic conditions.
* Collaborates with user behavior pattern training in real time to enhance recommendation quality over time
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

## High-Level System Architecture

![High-Level System Architecture](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Untitled%20diagram-2025-04-09-221122.png)

**Diagram Explanation:**

The diagram above presents an overview of the main elements and data flow from the application to user input, up to the final.

**User Inputs: Image, Weather, Calendar**
* The user provides a URL to the image (or uploaded image), while the application fetches the most recent weather conditions (using a Weather API) as well as upcoming event data (using the Google Calendar API) to provide context.

**Frontend UI**
* Collects user inputs (e.g., URL of an image, event, location for weather), provides an end-user interface for wardrobe organization, and passes requests to the backend server.

**Backend Server (Express, MongoDB, etc.)**
* Acts as the orchestrator core. It receives requests from the frontend, gets necessary data from MongoDB (for user profiles, outfit history, and clothes items), and invokes the Hybrid Engine to compute recommendations.

**Hybrid Engine: Scoring & Fusion**
* The center of the recommendation system. It processes:
* **MobileNet (Feature Extraction):** Produces feature vectors of pictures to learn about their visual characteristics (color, style, pattern, etc.).
* **Weather API (Live Weather Data):** Retrieves live or forecasted weather data to guide outfit choices.
* **Google Calendar API (Event Data):** Scans upcoming activities (e.g., a corporate event or a social gathering) and ensures that the recommended outfits are suitable for the activity.

With a hybrid approach, the engine uses visual similarity, historical dress choice data, weather data, and event data to make contextually relevant recommendations.

**Recommendation Output**
* Returns ranked dress recommendations to the frontend, with users seeing the recommended items with reason or context (e.g., "Perfect for cold weather," "Ideal for a formal event," etc.)

## Detailed Recommendation Flow

![Detailed Recommendation Flow](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Untitled%20diagram-2025-04-09-222158.png)

**Diagram Explanation:**

The following diagram shows the step-by-step algorithm within the Hybrid Engine, from the user query to the generation of final recommendations:

**User Query**
* The user submits an image URL, desired event type (e.g., "casual," "formal"), and current temperature.

**Download & Decode Image**
* The image is downloaded by the system from the provided URL and decoded into a format appropriate for the neural network (MobileNet).

**Extract Features using MobileNe**
* MobileNet takes the decoded image and produces a feature vector. The vector is a small numerical feature of salient visual features.

**Get User's Outfit History**
* The system asks the history of earlier outfits the user has worn. The outfits have retained feature vectors (precomputed from previous upload), event at which they were worn, and temperature then.

**Calculate Cosine Similarity**
* For each of the user's historical outfits, the system calculates the cosine similarity between the stored feature vector and the query image's feature vector. This represents how visually equivalent they are.

**Adjust Score with Event Factor**
* If an historical outfit has the same type of event as the user has planned, then the system bumps up the similarity score.

**Adjust Score with Temperature Factor**
* If the temperature observed for a past outfit is close to the user's current temperature, the system once more raises the score. This will enhance weather-appropriate outfits' rankings.

**Calculate Final Recommendation Score**
* After all the modifications, a single numeric score indicates how applicable each outfit is for this particular query.

**Sort Outfits by Score & Choose Top 5**
* The algorithm sorts the user's outfits based on their final scores and selects optimal recommendations (e.g., top 5) for best relevance.

**Return Ranked Outfit Recommendations**
* The ranked list is sent back to the frontend, allowing the user to view outfits that are both visually relevant and contextually suitable to the current weather and occasion.











