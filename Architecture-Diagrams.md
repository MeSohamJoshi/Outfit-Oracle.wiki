# Architecture Diagrams

## High-Level Context Diagram (C4 - Level 1)

_Include a short explanation of the diagram and paste the image directly into your wiki._

![Context Diagram](https://github.com/MeSohamJoshi/Outfit-Oracle/blob/main/Wiki%20Images/Context%20Diagram.png)

**Diagram Explanation:**
- **User** interacts with the **Outfit Oracle Web App**.  
- **Web App** calls the **Node.js/Express API**.  
- **API** communicates with **MongoDB** to store wardrobe and outfit data.  
- **Weather API** is an external service polled by the backend for real-time weather data.

## Container Diagram (C4 - Level 2)

![Container Diagram](../path/to/your/container-diagram.png)

**Diagram Explanation:**
- **Browser/React Frontend** handles UI and calls REST endpoints.
- **Express Backend** manages core business logic, user auth, AI integrations.
- **MongoDB** stores user data, outfit logs, clothing items.
- **External Services** (e.g., weather API) supply data for recommendations.

## Legend / Key
- **Arrows**: Indicate directional data flow (HTTP requests, DB queries).
- **Boxes**: System components or external services.

**Additional Clarifications**:
- *If needed*, add more verbiage here to clear up how data flows between each component.
