# GAIT Project Wiki - by A&D Web Solutions

## Frontend Implementation

The frontend of the GAIT system is built using **React**, a popular JavaScript library for building user interfaces. The implementation focuses on creating a seamless and intuitive user experience, with features like voice input, multi-lingual support, and user authentication. Below is an overview of the key components and their implementation.

### **App Component**
The `App` component serves as the entry point for the React application. It uses **React Router** to manage navigation between different pages and routes. The `UserContextProvider` wraps the entire application, providing global state management for user authentication and profile data.

```javascript
import React from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import QueryPage from "./pages/QueryPage";
import Layout from "./components/Layout";
import HomePage from "./pages/HomePage";
import TutorialPage from "./pages/TutorialPage";
import UserContextProvider from "./hooks/context";
import UserProfile from "./pages/UserProfile";
import SignInPage from "./pages/SignInPage";
import NotFound from "./pages/NotFound";
import PrivateRoutes from "./components/PrivateRoutes";
import ResultsPage from "./pages/ResultsPage";

function App() {
  return (
    <div className="App">
      <BrowserRouter>
        <UserContextProvider>
          <Routes>
            <Route path="*" element={<NotFound />} />
            <Route path="/" element={<Layout />}>
              <Route index element={<HomePage />} />
              <Route path="tutorial" element={<TutorialPage />} />
              <Route path="sign-in" element={<SignInPage />} />
              <Route element={<PrivateRoutes />}>
                <Route path="query" element={<QueryPage />} />
                <Route path="profile" element={<UserProfile />} />
                <Route path="result" element={<ResultsPage />} />
              </Route>
            </Route>
          </Routes>
        </UserContextProvider>
      </BrowserRouter>
    </div>
  );
}

export default App;
```

- **React Router**: Manages navigation between pages like `HomePage`, `QueryPage`, `UserProfile`, and `SignInPage`.
- **PrivateRoutes**: Ensures that certain routes (e.g., `QueryPage`, `UserProfile`) are only accessible to authenticated users.
- **UserContextProvider**: Provides global state management for user authentication and profile data.

### **Authentication and Private Routes**
The `PrivateRoutes` component ensures that only authenticated users can access certain routes. It checks the user's authentication status using the `useAuth` hook and redirects unauthenticated users to the sign-in page.

```javascript
import { Outlet, Navigate } from "react-router-dom";
import { useAuth } from "../hooks/context.js";

const PrivateRoutes = () => {
  const { userData } = useAuth();
  return userData.email !== "" ? <Outlet /> : <Navigate to="/sign-in" />;
};
export default PrivateRoutes;
```

- **useAuth Hook**: Retrieves the user's authentication status from the global context.
- **Navigate**: Redirects unauthenticated users to the sign-in page.

### **Layout Component**
The `Layout` component defines the structure of the application, including the navigation bar and dropdown menu. It dynamically adjusts the navigation links based on the user's authentication status.

### **User Context and Authentication**
The `UserContextProvider` manages the global state for user authentication, including login, registration, and logout functionality. It uses **localStorage** to persist user data across sessions.

### **QueryPage Component**
The `QueryPage` component allows users to submit queries via text or voice input. It uses the **webkitSpeechRecognition** API for voice input and sends the query to the backend for processing.

### **SignInPage Component**
The `SignInPage` component handles user authentication, including login and registration. It uses the `useAuth` hook to manage authentication state and provides form validation for email and password fields.

- **Form Validation**: Validates email, password, and confirm password fields.
- **Login and Registration**: Handles user authentication using the `useAuth` hook.

### **UserProfile Component**
The `UserProfile` component allows users to manage their profile, including updating their profile picture, changing their password, and viewing their query history and saved results.

---

## Backend Implementation: **Integrator API**  

The **Integrator API** serves as the middleware that connects GAIT with various external data sources, including **GraphQL APIs, SPARQL endpoints, and RDF data sources**. It enables the system to execute dynamic queries against multiple API architectures and return structured results to the user interface.  

### **Core Functionalities**  

1. **GraphQL Query Execution**  
   - The API allows users to execute GraphQL queries on **public GraphQL endpoints**, such as:  
     - **SpaceX API** – Provides data on past and upcoming space launches.  
     - **Countries API** – Retrieves country-related information, including names, codes, and continent details.  
     - **TMDb API** – Fetches movie and TV show data from The Movie Database (TMDb).  
   - Requests are sent via the **RequestsHTTPTransport** module from the `gql` library, ensuring efficient execution of queries.  
   - The API dynamically routes requests to the appropriate GraphQL endpoint based on user input.  

2. **SPARQL Query Execution**  
   - The API supports **SPARQL queries** for linked data sources, particularly **DBpedia**, which provides structured Wikipedia data.  
   - Using the **SPARQLWrapper** library, it submits queries to a SPARQL endpoint and retrieves results in JSON format.  
   - This enables integration with **semantic web data**, broadening the range of accessible information.  

### **API Endpoints**  

The **Integrator API** exposes two primary endpoints for handling different types of queries:  

1. **`/graphql-query` (POST)**  
   - Accepts a **GraphQL query** and the target **API name**.  
   - Routes the request to the correct GraphQL API and returns the structured response.  
   - Example request:  
     ```json
     {
       "query": "{ launchesPast(limit: 5) { mission_name launch_date_local } }",
       "api_name": "spacex"
     }
     ```
   - Example response:  
     ```json
     {
       "launchesPast": [
         {
           "mission_name": "Starlink-15 (v1.0)",
           "launch_date_local": "2020-10-24T11:31:00-04:00"
         }
       ]
     }
     ```  

2. **`/sparql-query` (POST)**  
   - Accepts a **SPARQL query** and the target **SPARQL API name**.  
   - Currently supports **DBpedia** as the default SPARQL endpoint.  
   - Example request:  
     ```json
     {
       "query": "SELECT ?subject ?predicate ?object WHERE { ?subject ?predicate ?object } LIMIT 10",
       "api_name": "dbpedia"
     }
     ```
   - Example response:  
     ```json
     {
       "results": [
         {
           "subject": "http://dbpedia.org/resource/Albert_Einstein",
           "predicate": "http://dbpedia.org/ontology/birthPlace",
           "object": "http://dbpedia.org/resource/Germany"
         }
       ]
     }
     ```  

### **Swagger API Documentation**  

To improve usability, the Integrator API is documented using **Swagger**, providing an interactive interface for testing endpoints and exploring request/response formats.  

---

# Query Generator API - Backend Documentation

## Overview

The **Query Generator API** is responsible for generating GraphQL queries based on natural language input. It processes user queries, maps them to appropriate GraphQL APIs, and returns structured data.

---

## 📌 Features

- **Natural Language Query Interpretation**: Converts user input into GraphQL queries.
- **Multilingual Support**: Handles English, Romanian, and German.
- **GraphQL Query Execution**: Sends requests to GraphQL APIs and returns structured results.
- **SPARQL Query Storage**: Saves queries and responses in RDF format.
- **API-agnostic Design**: Supports multiple GraphQL endpoints.

---

## 🏗️ API Endpoints

### 🔹 Process Natural Language Query

**Endpoint:** `POST /query`

**Description:** Converts a natural language query into a GraphQL query and returns results.

#### **Request Body:**

```json
{
  "user_input": "What is the capital of France?"
}
```

#### **Response:**

```json
{
  "query": "{ country(code: \"FR\") { name capital currency languages { name } } }",
  "response": {
    "data": {
      "country": {
        "name": "France",
        "capital": "Paris",
        "currency": "EUR",
        "languages": [{ "name": "French" }]
      }
    }
  },
  "link": "http://localhost:5001/query/8a056e1a-3897-4440-a391-a3d291c1de8c"
}
```

---

### 🔹 Retrieve Stored Queries

**Endpoint:** `GET /queries`

**Description:** Returns a list of stored query IDs.

#### **Response:**

```json
[
  { "queryID": "http://localhost:5001/query/8a056e1a-3897-4440-a391-a3d291c1de8c" },
  { "queryID": "http://localhost:5001/query/3faa5b9b-8f81-401b-b5dd-8955fbeda615" }
]
```

---

### 🔹 Execute SPARQL Query

**Endpoint:** `POST /sparql`

**Description:** Executes a SPARQL query on stored RDF data.

#### **Request Body:**

```json
{
  "query": "PREFIX ex: <http://example.org/queries#> SELECT ?userQuery WHERE { ?query ex:userQuery ?userQuery . }"
}
```

#### **Response:**

```json
[
  { "userQuery": "What is the capital of France?" },
  { "userQuery": "Capital of Germany?" }
]
```

---

## 🛠️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.wiki.git
cd YOUR_REPO.wiki
```

### 2️⃣ Run the Backend with Docker

```bash
docker-compose up --build
```

### 3️⃣ Run Tests

```bash
docker-compose exec backend pytest tests.py
```

---

## 📌 Supported GraphQL APIs

| API Name  | Base URL                              |
| --------- | ------------------------------------- |
| Countries | `https://countries.trevorblades.com/` |
| SpaceX    | `https://api.spacex.land/graphql/`    |

---

## 📝 Contributing

- Fork the repository.
- Create a feature branch.
- Commit your changes.
- Submit a pull request.

---

## 📜 License

This project is licensed under the **MIT License**.

🔥 Now you're ready to use the **Query Generator API**! 🚀

---

## Sequence Diagram: Full Query Flow with Voice

The sequence diagram below outlines the end-to-end flow of a user query in the GAIT system, starting from user authentication to displaying results and optional bookmarking or downloading. The diagram highlights the interactions between the user, the React application, backend APIs, and external services like Google Speech-to-Text, Google Translate, and public GraphQL APIs.

![sequence](https://github.com/user-attachments/assets/ce946359-5f87-4468-9885-1d90134bb7f6)

### **Diagram Description**

1. **User Authentication**:
   - The user logs in by entering their credentials into the React application.
   - The React application sends the credentials to the **Authentication API** for verification.
   - The Authentication API checks the credentials against the **User Profile Database** and returns a success or failure status.
   - If authentication is successful, the user gains access to the platform.

2. **Voice Input Processing**:
   - The user speaks their query, which is captured as audio input by the React application.
   - The React application sends the audio input to the **Google Speech-to-Text API** for conversion into text.
   - The Google Speech-to-Text API returns the transcribed text to the React application.

3. **Translation (if needed)**:
   - If the user’s input is in a language other than the default (e.g., English), the React application sends the text to the **Google Translate API** for translation.
   - The Google Translate API returns the translated text to the React application.

4. **Query Generation and Execution**:
   - The React application sends the translated or original text query to the **Query Generator API**.
   - The Query Generator API constructs a valid GraphQL query based on the user’s input and sends it to the **Integrator API**.
   - The Integrator API forwards the GraphQL query to the relevant **Public GraphQL APIs**.
   - The Public GraphQL APIs process the query and return the results to the Integrator API.

5. **Result Translation (if needed)**:
   - If the results need to be translated into the user’s preferred language, the Integrator API sends the results to the Google Translate API.
   - The Google Translate API returns the translated results to the Integrator API.

6. **Result Storage and Display**:
   - The Integrator API sends the final results (translated, if applicable) back to the Query Generator API.
   - The Query Generator API stores the query and its results in the **Query History Database** for future reference.
   - The Query Generator API sends the results to the React application, which displays them to the user.

7. **Optional Bookmarking or Downloading**:
   - If the user chooses to bookmark or download the results, the React application sends the request to the Query Generator API.
   - The Query Generator API updates the bookmark status in the Query History Database or prepares the results for download.
   - The Query Generator API confirms the action to the React application, which notifies the user.

---

### **Key Interactions and Components**
- **React Application**: The frontend interface that handles user interactions, including login, voice input, and displaying results.
- **Authentication API**: Manages user authentication by verifying credentials against the User Profile Database.
- **Google Speech-to-Text API**: Converts voice input into text for processing.
- **Google Translate API**: Translates text input and results to support multi-lingual interactions.
- **Query Generator API**: Constructs valid GraphQL queries based on user input and manages query history.
- **Integrator API**: Handles communication with external GraphQL APIs and manages result translation.
- **Public GraphQL APIs**: External APIs that provide the requested data.
- **Query History Database**: Stores user queries, results, and bookmarks for future access.

---

## Use Case Diagram

![usecase](https://github.com/user-attachments/assets/b6688a94-2784-493b-8f30-8cff5c67451e)

### **Workflow Summary**
1. The user logs in and submits a query via voice or text.
2. The system processes the input, translating it if necessary, and generates a GraphQL query.
3. The query is executed against external GraphQL APIs, and the results are translated (if needed) and displayed to the user.
4. The user can optionally bookmark or download the results for future use.

---

## **APIs Used in GAIT**  

The GAIT system leverages several external APIs to enhance functionality, including **Google Speech-to-Text API and Public GraphQL APIs**. These APIs play a critical role in enabling natural language processing, multilingual support, and seamless interaction with GraphQL data sources.  

### **1. Google Speech-to-Text API**  
The **Google Speech-to-Text API** enables **voice-based interaction** within GAIT, allowing users to dictate their queries instead of typing them manually.  

- When a user **submits a voice query**, the **frontend captures the audio input** and sends it to the Google Speech-to-Text API.  
- The API **transcribes the speech into text**, which is then processed by the **Natural Language Understanding (NLU) module** to extract query intent.  
- The converted text is subsequently used to **generate a structured GraphQL query**.   

### **2. Public GraphQL APIs**  
GAIT is designed to interact with **various public GraphQL APIs**, enabling users to query real-world datasets without manually crafting GraphQL queries.  

Currently, GAIT integrates with the following **public GraphQL APIs**:  

- **SpaceX API** – Retrieves data on past and upcoming space launches.  
- **Countries API** – Provides country-related information such as names, continents, and languages.  
- **TMDb API** – Fetches movie and TV show data from The Movie Database (TMDb).  

**Example GraphQL query to SpaceX API:**  
```graphql
{
  launchesPast(limit: 5) {
    mission_name
    launch_date_local
  }
}
```  
**Example JSON response:**  
```json
{
    "launchesPast": [
        {
            "launch_date_local": "2006-03-25T10:30:00+12:00",
            "mission_name": "FalconSat"
        },
        {
            "launch_date_local": "2007-03-21T13:10:00+12:00",
            "mission_name": "DemoSat"
        },
        {
            "launch_date_local": "2008-08-03T15:34:00+12:00",
            "mission_name": "Trailblazer"
        },
        {
            "launch_date_local": "2008-09-28T11:15:00+12:00",
            "mission_name": "RatSat"
        },
        {
            "launch_date_local": "2009-07-13T15:35:00+12:00",
            "mission_name": "RazakSat"
        }
    ]
}
```  
---

### **Tags**
`project`, `infoiasi`, `wade`, `web`, `sequence-diagram`, `query-flow`, `react`, `python`, `javascript`, `nodejs`, `implementation`, `code`
