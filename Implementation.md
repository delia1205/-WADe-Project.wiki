# GAIT Project Wiki - by A&D Web Solutions


- How the system was built:
  - Frontend: React Application.
  - Backend: Query Generator API, Integrator API.
  - APIs used: Google Speech-to-Text, Google Translate, Public GraphQL APIs.
- Tags: project, infoiasi, wade, web

---

## Sequence Diagram: Full Query Flow with Voice, Translation, and Bookmarking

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

### **Tags**
`project`, `infoiasi`, `wade`, `web`, `sequence-diagram`, `query-flow`
