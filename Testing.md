# GAIT Project Wiki - by A&D Web Solutions

TO BE ADDED:
- Test cases and results.
- Validation of natural language processing and API integration.

---

## **Testing the Integration API**  

The **Integration API** undergoes rigorous testing to verify its ability to process GraphQL and SPARQL queries accurately while handling various edge cases. The test suite, implemented using **pytest**, focuses on key aspects such as **successful API responses, missing parameters, and unsupported APIs**.  

### **Test Setup**  

- The tests utilize `pytest` for unit and integration testing.  
- A **Flask test client** is used to simulate API requests in a controlled environment.  
- The `mocker` library is used to **mock API responses**, ensuring tests run independently of external services.  

### **GraphQL Query Tests**  

#### ✅ **Successful GraphQL Query Execution**  
- This test **mocks** a response from a GraphQL API (e.g., SpaceX API).  
- It sends a query and verifies that the **expected JSON structure** is returned.  
- **Expected Behavior**: The API should correctly forward the request, retrieve data, and return a **200 OK** response.  
- **Example Test Case:**  
  ```python
  def test_graphql_query_success(client, mocker):
      mock_response = {"data": {"launchesPast": [{"mission_name": "Apollo 11"}]}}
      mocker.patch("main.make_graphql_request", return_value=mock_response)

      response = client.post("/graphql-query", json={
          "query": "{ launchesPast(limit: 1) { mission_name } }",
          "api_name": "spacex"
      })

      assert response.status_code == 200
      assert response.json == mock_response
  ```
  
#### ❌ **Handling Missing Parameters in GraphQL Queries**  
- This test ensures that the API **returns an error** when required parameters (`query` and `api_name`) are missing.  
- **Expected Behavior**: The API should return a **400 Bad Request** with an error message.  
- **Example Test Case:**  
  ```python
  def test_graphql_query_missing_params(client):
      response = client.post("/graphql-query", json={})
      assert response.status_code == 400
      assert response.json == {"error": "Missing query or api_name"}
  ```

#### ❌ **Handling Unsupported GraphQL APIs**  
- This test checks that **unknown or unsupported API names** result in an error.  
- **Expected Behavior**: The API should return a **400 Bad Request** with an appropriate error message.  
- **Example Test Case:**  
  ```python
  def test_graphql_query_unsupported_api(client):
      response = client.post("/graphql-query", json={
          "query": "{ launchesPast(limit: 1) { mission_name } }",
          "api_name": "unknown_api"
      })

      assert response.status_code == 400
      assert response.json == {"error": "Unsupported API"}
  ```

### **SPARQL Query Tests**  

#### ✅ **Successful SPARQL Query Execution**  
- This test **mocks** a response from a SPARQL endpoint (e.g., DBpedia).  
- It verifies that the **API correctly processes and returns structured results**.  
- **Expected Behavior**: The API should retrieve SPARQL results and return a **200 OK** response.  
- **Example Test Case:**  
  ```python
  def test_sparql_query_success(client, mocker):
      mock_response = {"head": {"vars": ["subject", "predicate", "object"]}, "results": {"bindings": []}}
      mocker.patch("main.make_sparql_request", return_value=mock_response)

      response = client.post("/sparql-query", json={
          "query": "SELECT ?subject ?predicate ?object WHERE { ?subject ?predicate ?object } LIMIT 1",
          "api_name": "dbpedia"
      })

      assert response.status_code == 200
      assert response.json == mock_response
  ```

#### ❌ **Handling Missing Parameters in SPARQL Queries**  
- This test ensures that the API returns an error when `query` or `api_name` is missing.  
- **Expected Behavior**: The API should return a **400 Bad Request** with an error message.  
- **Example Test Case:**  
  ```python
  def test_sparql_query_missing_params(client):
      response = client.post("/sparql-query", json={})
      assert response.status_code == 400
      assert response.json == {"error": "Missing query or api_name"}
  ```

#### ❌ **Handling Unsupported SPARQL APIs**  
- This test checks that unknown SPARQL endpoints trigger an error.  
- **Expected Behavior**: The API should return a **400 Bad Request** if the provided `api_name` is not supported.  
- **Example Test Case:**  
  ```python
  def test_sparql_query_unsupported_api(client):
      response = client.post("/sparql-query", json={
          "query": "SELECT ?subject ?predicate ?object WHERE { ?subject ?predicate ?object } LIMIT 1",
          "api_name": "unknown_api"
      })

      assert response.status_code == 400
      assert response.json == {"error": "Unsupported API"}
  ```


**Screenshot**:

![tests-integrator](https://github.com/user-attachments/assets/d5bc0567-2ed1-4bce-94aa-48c6250a0684)

**Backend API Tests**:

#### ✅ **GraphQL Query Execution**
This test submits a natural language query and verifies that the correct GraphQL response is returned.

**Expected Behavior:** The API should return a 200 OK response with both query and response fields.

**Example Test Case:**
 ```python
  def test_graphql_query(client):
      response = client.post('/query', json={'user_input': 'What is the capital of France?'})
      assert response.status_code == 200
      data = response.json()
      assert 'query' in data
      assert 'response' in data
 ```

#### ✅ **RDF Retrieval**
This test retrieves RDF data in Turtle format and verifies its correctness.

**Expected Behavior:** The API should return a 200 OK response with RDF data starting with @prefix.

**Example Test Case:**
```python
def test_rdf_retrieval(client):
    response = client.get('/rdf?format=turtle')
    assert response.status_code == 200
    assert response.text.startswith("@prefix")
```

#### ✅ **SPARQL Query Execution**
This test executes a sample SPARQL query and verifies the results.

**Expected Behavior:** The API should return a 200 OK response with query results.

**Example Test Case:**
```python
def test_sparql_query(client):
    sparql_query = {
        "query": "PREFIX ex: <http://example.org/queries#> SELECT ?userQuery WHERE { ?query ex:userQuery ?userQuery . }"
    }
    response = client.post('/sparql', json=sparql_query)
    assert response.status_code == 200
    data = response.json()
    assert len(data) > 0
---

## **Tags**

`project`, `infoiasi`, `wade`, `web`, `tests`