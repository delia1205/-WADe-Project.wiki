# GAIT Project Wiki - by A&D Web Solutions


During the development of GAIT, several challenges were encountered, requiring innovative solutions to ensure smooth functionality and user experience.

### **Challenge: Natural Language Understanding Accuracy**
One of the primary difficulties was ensuring that the system correctly interprets natural language queries and maps them to valid GraphQL queries. Misinterpretation of user intent could lead to incorrect or failed API requests.

**Solution:**
To address this, we implemented a **Natural Language Understanding (NLU) module** that leverages machine learning models trained on diverse datasets. Additionally, the system incorporates **GraphQL Introspection** to better understand the API schema and refine query generation based on actual API structures.

### **Challenge: Multi-Lingual Support**
Handling multiple languages posed a challenge in both query processing and response interpretation. Different languages have unique structures that could affect translation accuracy. As a **solution**, we integrated **Google Translate API** to facilitate seamless translation of queries and responses. 

### **Challenge: Voice Input Processing**
Recognizing and converting voice queries into structured text while maintaining accuracy was a significant challenge, especially with variations in accents and speech patterns. The **solution** we settled on was to utilize **Google Speech-to-Text API**, which provides high accuracy in voice recognition. 

### **Challenge: GraphQL Query Generation**
Dynamically constructing correct GraphQL queries based on user intent and available API schema required careful handling to avoid syntax errors and missing parameters.

**Solution:**
The **Query Generator** was designed to use schema introspection, ensuring that only valid API queries are formed. 

### **Challenge: Efficient API Integration and Response Formatting**
Different GraphQL APIs have varied response structures, making it challenging to standardize results for the user interface.

**Solution:**
We developed a different templates for the results page in the User Interface, for every public API recognised by the Query Generator.

---

## **Tags**
`project` `infoiasi` `wade` `web` `graphql`


