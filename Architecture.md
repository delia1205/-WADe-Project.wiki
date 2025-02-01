# GAIT Project Wiki - by A&D Web Solutions


The architecture of GAIT follows a **service-oriented** approach, designed to process natural language queries and interact with multiple GraphQL APIs efficiently. The system consists of several core components that work together to transform user inputs into structured GraphQL queries and return meaningful results.

#### General Architecure Diagram:
![general-architecture](https://github.com/user-attachments/assets/5e4530ed-ab36-48ee-9d15-674ec4e6bf19)

### **High-Level System Overview**
The GAIT system is composed of three major layers: **User Interface (UI), Processing Layer, and API Integration Layer**.

1. **User Interface (UI)**
   - Built as a **React-based Single Page Application (SPA)**.
   - Accepts both **text and voice input** for querying GraphQL APIs.
   - Displays formatted responses received from the backend.

2. **Processing Layer**
   - **Natural Language Understanding (NLU) Module**: Processes user queries, extracts intent, and translates them into structured formats.
   - **GraphQL Introspection Service**: Analyzes and retrieves the schema of target GraphQL APIs to understand available queries and data structures.
   - **Query Generator**: Constructs valid GraphQL queries based on the extracted intent and API schema.
   - **Result Formatter**: Processes and structures API responses into a user-friendly format before sending them to the UI.

3. **API Integration Layer**
   - **API Integrator**: Manages requests to external GraphQL APIs, ensuring efficient data retrieval and error handling.
   - **Authentication Module**: Handles user authentication where necessary for accessing restricted GraphQL endpoints.
   - **External APIs**: Includes services such as **Google Speech-to-Text API** (for voice input processing) and **Google Translate API** (for multi-lingual support).

### **System Workflow**
1. **User Input Processing**
   - The user submits a query via text or voice.
   - If voice input is used, it is converted to text using the **Google Speech-to-Text API**.
   - If the input language is different from English, the **Google Translate API** translates it before processing.

2. **Query Generation**
   - The **NLU Module** extracts key information and determines the user’s intent.
   - The **GraphQL Introspection Service** retrieves API schema details.
   - The **Query Generator** constructs a valid GraphQL query based on the API schema and user intent.

3. **Data Retrieval & Response Formatting**
   - The **API Integrator** sends the query to the target **GraphQL API**.
   - The API response is processed by the **Result Formatter**, structuring it into a readable format.
   - The formatted result is displayed on the UI.

#### System Context Diagram:
![system-context](https://github.com/user-attachments/assets/5eb103f1-22a0-4ae3-a0e7-d54fd1d2eda5)


### **System Context Overview**
The system context diagram provides a high-level view of the interactions between the GAIT platform and external systems. Here’s a breakdown of the key components and their interactions:

- AAD GAIT Platform User: The end-user interacts with the platform through a React application, performing actions like authentication, querying, and profile updates.
- React Application: The front-end interface that handles user interactions, including voice and text input, and displays query results.
- Google Speech-to-Text System: Converts user voice input into text for processing.
- Google Translate System: Translates user text input into the preferred language if necessary.
- AAD GAIT Platform System: The core platform system that includes the UI, NLU component, query generator, and integrator APIs.
- Database (MongoDB): Stores user profile information, query history, and bookmarked results.
- Public GraphQL API Systems: External APIs that the platform queries to retrieve data.
- Google Firebase Storage System: Stores user profile pictures and other media.


#### Container Diagram:
![container](https://github.com/user-attachments/assets/55887eab-9de1-4750-b87d-2ad41a6dacd7)


### **Key Architectural Benefits**
- **Modular and Scalable**: The service-oriented architecture allows easy integration with new GraphQL APIs and additional NLP improvements.
- **Multi-Lingual Support**: The integration with Google Translate API ensures accessibility for a global user base.
- **Flexible Input Handling**: Supports both text and voice-based interactions for a seamless user experience.
- **Efficient Query Processing**: The introspection service ensures that GraphQL queries are constructed dynamically and accurately.

By following this architecture, GAIT provides an **intuitive, intelligent, and flexible** way for users to interact with GraphQL APIs using natural language.

---

### **Tags**
`project` `infoiasi` `wade` `web` `system` `diagrams` `usecase` `sequence` `c4model` `flow`


