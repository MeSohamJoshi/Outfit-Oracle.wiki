# Technology Stack

Below is a breakdown of the tools, languages, and infrastructure we plan to use.

## Frontend
#### React.js (v18+)

**Purpose:**
* Provides a new, component-based frontend for the web app.
* Supports fast updates and seamless rendering using the Virtual DOM.
* Supports easy state management using React hooks and Redux (if needed).

**Rationale:**
* Huge ecosystem and community backing, which makes debugging and learning easier.
* Extremely efficient in building single-page applications (SPAs), reducing page reloads.
* Reusable component-based structure, which makes UI development modular and scalable.

#### Tailwind CSS (v3+)

**Purpose:**
* A utility-first CSS framework for building neat and responsive UIs quickly.
* Helps to develop a consistent design system with less custom CSS code.

**Rationale:**
* Fast development using pre-defined utility classes to style elements.
* Compact and optimized CSS bundle, which improves website performance.
* Highly customizable to fit branding and user interface needs.

## Backend
#### Node.js (v18 LTS) + Express.js (v4+)

**Purpose:**
* Handles REST API requests, performs business logic, and communicates with the database.
* Provides a light-weight, event-driven backend capable of efficiently processing multiple concurrent requests.

**Rationale:**
* End-to-end JavaScript development, hence simple to communicate between frontend and backend.
* Non-blocking I/O model, hence it is extremely scalable and efficient to use in real-time applications.
* Extensive package ecosystem (NPM) for easy integration with authentication, security, and performance libraries.

#### Mongoose (v6+) for MongoDB

**Purpose:**
* Offers an object modeling tool with formal schema definitions and simple query execution.
* Makes MongoDB interactions simpler through models, validations, and middleware hooks.

**Rationale:**
* Maintains schema consistency without losing MongoDB flexibility.
* Minimizes database queries manually with built-in CRUD operations.
* Offers pre- and post-hooks, making it simple to incorporate business logic.

## Database
#### MongoDB (v5+)

**Purpose:**
* Stores user profiles, clothing items, outfit history, and AI-generated recommendations.
* Employs document-based storage, which is flexible for storing diverse wardrobe data.

**Rationale:**
* Schema flexibility allows effortless adjustments as features evolve.
* Cloud-hosted and scalable (MongoDB Atlas), with minimal maintenance overhead.
* Supports indexing, aggregation, and geospatial queries, which are useful for personalized recommendations.

## Hosting & Infrastructure
#### GitHub (Version Control & Repository Management)

**Purpose:**
* Manages and stores all source code for frontend, backend, and AI components.
* Provides team collaboration, issue tracking, and project management.

**Rationale:**
* Industry standard of versioning, guaranteeing code safety and roll-back capability.
* Supports pull request and branching workflows, enabling organized development.
* Integration with CI/CD tools for automated building, testing, and deployment.

#### GitHub Actions (CI/CD Pipeline)

**Purpose:**
* Automates code building, testing, and deployment to prevent human error.
* Guarantees code quality by executing automated tests prior to merging changes.

**Rationale:**
* Executes on GitHub infrastructure, removing the requirement for external CI/CD environments.
* Supports custom workflows, which makes it versatile for frontend, backend, and database migrations.
* Automatically triggers builds and deployments for continuous integration and delivery.

#### AWS S3 (Image Storage)

**Purpose:**
* Stores user-uploaded wardrobe images in a highly secure, scalable cloud storage service.

**Rationale:**
* Pay-as-you-go pricing model, minimizing costs for low-traffic usage.
* Highly durable and available, with quick image retrieval in the web app.
* Simple to integrate with AWS Lambda, with enhanced performance for AI-based image processing.

#### AWS Lambda 

**Purpose:**
* May serve as an alternative hosting platform for rapid backend deployments.

**Rationale:**
* Simple deployment setup for test environments prior to final AWS deployment.
* DevOps is facilitated with automatic deployment from GitHub.

## Other Tools & Services
### Testing Tools

#### Jest or Mocha (Backend Testing)

**Purpose:**
* Automates unit testing of API endpoints and business logic.
* Ensures backend code is bug-free and stable prior to deployment.

**Rationale:**
* Jest offers fast, stable test runs for Node.js applications.
* Mocha has rich test report features and decent Express.js integration.

#### Selenium or Cypress (Frontend Testing)

**Purpose:**
* Automates UI tests for ensuring page interaction, responsiveness, and user workflows.

**Rationale:**
* Cypress excels at React.js component and UI interaction testing.
* Selenium offers cross-browser testing for ensuring compatibility.

### Linting & Code Formatting
#### ESLint & Prettier

**Purpose:**
* Enforces uniform code standards and minimizes syntax errors.

**Rationale:**
* Prevents styling discrepancies within the team.
* Formats code automatically, making it more readable and maintainable.

### Third-Party APIs & AI Services
#### OpenWeatherMap API (Weather Data for Outfit Suggestions)

**Purpose:**
* Fetches real-time weather data for AI to recommend proper clothes to wear.

**Rationale**:
* Accurate temperature, humidity, and forecast details.
* Seamless integration with Node.js backend for effortless outfit planning.

#### TensorFlow.js or scikit-learn (Future AI/ML Development)

**Purpose:**
* Enhances AI-driven recommendations by modeling user behavior and wardrobe utilization patterns.

**Rationale:**
* TensorFlow.js allows AI model runtimes directly in the browser, which reduces server costs.
* scikit-learn contains pre-existing machine learning methods for recommendation systems.


