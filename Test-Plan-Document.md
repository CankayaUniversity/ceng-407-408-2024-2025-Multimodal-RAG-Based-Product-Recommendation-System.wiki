# 1. INTRODUCTION

## 1.1 Version Control

| Version No | Description of Changes | Date          |
|------------|------------------------|---------------|
| 1.0        | First Version          | May 5, 2025|



## 1.2 Overview
This project aims to test the effectiveness and functionality of a multimodal AI-driven product recommendation system that uses Retrieval-Augmented Generation (RAG) techniques. The platform supports both text and image inputs to provide personalized fashion and cosmetic product suggestions. 

## 1.3 Scope Scope
The scope of this document includes the implementation and validation of the RAG-based recommendation engine, interactive chatbot, multimodal input processing, and dynamic filtering capabilities. It involves test design, test case development, feature validation, and pass/fail criteria for system evaluation. 

## 1.4 Terminology

| Acronym | Definition                                  |
|---------|--------------------------------------------|
| SRS     | Software Requirements Specification        |
| SDD     | Software Design Document                   |
| RAG     | Retrieval-Augmented Generation             |
| LLM     | Large Language Model                       |
| HCI     | Human-Computer Interaction                 |
| API     | Application Programming Interface          |
| DB      | Database                                   |
| UI      | User Interface                             |



# 2. FEATURES TO BE TESTED

### **Chatbot Conversation (CC):**

This feature enables users to interact with the system using natural language through a chatbot interface. It supports both text and image inputs, providing personalized recommendations and contextual insights. Testing will focus on response accuracy, speed, and user satisfaction.

### **User Management (UM):**

This functionality covers secure user registration and account creation. It ensures that new users can successfully sign up, and log out with proper validation and error handling for duplicate entries or invalid data. The tests will verify data integrity and the overall registration process.

### **Personalized Recommendation Generation (PRG):**

The system generates tailored product suggestions by processing multimodal inputs (text and images) using an RAG framework. This feature integrates user preferences and real-time trend data to deliver relevant recommendations. Testing will assess the relevance, timeliness, and personalization of the generated recommendations.

### **Trends Review (TR):**

This feature aggregates real-time fashion and cosmetic trends from external data sources and displays them to users. It is crucial to provide updated market insights that influence product recommendations. Tests will validate the accuracy and freshness of the trend data displayed

### **Search and Filter Options (SFO):**

Users can search for and filter products based on various criteria such as price, color, styles, categories, sustainability metrics, and different fabrics. This functionality ensures that users can efficiently narrow down product listings to meet their needs. Testing will focus on the accuracy of search results and the functionality of the filtering mechanism.

### **Product Comparison (PC):**

Users can compare multiple products using different attributes. This feature supports informed decision-making by presenting a clear comparison. Testing will check the correctness and clarity of the comparison output.

### **UI Interactions (UI):**
Users are in interaction with the UI on different pages. This functionality is necessary to ease the navigation and enhance user experience. Testing will focus on the general look of the interactions user has with the UI.


# 3. FEATURES NOT TO BE TESTED

Features not included in this testing phase are the non-critical aesthetic aspects of the user interface (e.g., advanced theming and visual customizations) and integration with external third-party services that do not affect the core recommendation functionalities. These components are considered stable and outside the scope of the current testing plan, which focuses on the system’s core functionalities and performance.


# 4. ITEM PASS/FAIL CRITERIA
A test case is considered passed if the actual output of the system aligns with the expected outcome.
A test case is considered failed if there is any deviation between the actual and expected results.

## 4.1 Exit Criteria
The testing of the Multimodal RAG-Based Product Recommendation System will be considered successful and complete when the following criteria are met:

- 100% of the planned test cases have been executed.

- At least 80% of the test cases must pass.

- All High and Medium Priority test cases must pass.

# 5. REFERENCES 
[1] [Software Requirements Specification (SRS)](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Multimodal-RAG-Based-Product-Recommendation-System/wiki/Software-Requirements-Specification-(SRS))

[2] [Software Design Description (SDD)](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Multimodal-RAG-Based-Product-Recommendation-System/wiki/Software-Design-Description-(SDD))

# 6.TEST DESIGN SPECIFICATIONS

## 6.1 User Management (UM)

### 6.1.1 Subfeatures to be tested

#### 6.1.1.1 User (UM.AD)
This subfeature ensures that users can register, log in, and manage their profiles securely, with proper validation and error handling

### 6.1.2 Test Cases

| TC ID     | Priority | Scenario Description                                                                 |
|-----------|----------|--------------------------------------------------------------------------------------|
| UM.AD.01  | High        | User registers with valid details and successfully logs in.                         |
| UM.AD.02  | High        | User attempts to log in with an incorrect or blank password, and the system returns an error message. |
| UM.AD.03  | High        | User attempts to log in with an incorrect or blank email, and the system returns an error message.    |

## 6.2 Personalized Recommendation Generation (PRG)
### 6.2.1 Subfeatures to be tested
#### 6.2.1.1 Text-Based Recommendations (PRG.TX)
 This subfeature processes text queries from users to generate tailored product recommendations using the RAG framework.
#### 6.2.1.2 Image-Based Recommendations (PRG.IMG)
 This subfeature processes uploaded images to generate visual recommendations based on product attributes and trends.

### 6.2.2 Test Cases

| TC ID      |  Priority | Scenario Description                                                                                              |
|------------|----------|-------------------------------------------------------------------------------------------------------------------|
| PRG.TX.01  | High        | User submits a valid text query and receives relevant product recommendations.                                   |
| PRG.IMG.01 | High        | User uploads an image and the system returns matching product suggestions based on visual features.              |
| PRG.TX.02  | Medium        | User submits an irrelevant text query and receives according answer suggesting user to enter relevant query.     |
| PRG.IMG.02 | Medium        | User uploads an irrelevant image and the system returns matching product suggestions based on visual features.   |

## 6.3 Trends Review (TR)
### 6.3.1 Subfeatures to be tested
#### 6.3.1.1 Real-Time Trend Analysis (TR.RT)
 This subfeature aggregates real-time fashion and cosmetic trends from external sources and displays them to users.
### 6.3.2 Test Cases

| TC ID     | Priority | Scenario Description                                                       |
|-----------|----------|----------------------------------------------------------------------------|
| TR.RT.01  | High        | User accesses the trends page and sees up-to-date trend data.             |
| TR.RT.02  | Medium        | System periodically refreshes trend data and displays updated insights.   |

## 6.4 Search and Filter Options (SFO) 
### 6.4.1 Subfeatures to be tested
#### 6.4.1.1 Multi-Criteria Search (SFO.MC)
This subfeature allows users to search for products using multiple criteria such as price, color, style, category, sustainability metrics, and fabric types.
### 6.4.2 Test Cases

| TC ID      | Priority | Scenario Description                                                                 |
|------------|----------|--------------------------------------------------------------------------------------|
| SFO.MC.01  | High        | User inputs multiple criteria and the system displays filtered product listings accurately. |
| SFO.MC.02  | Medium        | The system displays a 'No Results Found' message when no products match the selected criteria. |



## 6.5 Product Comparison (PC)
### 6.5.1 Subfeatures to be tested
#### 6.5.1.1 Comparison View (PC.CV)
This subfeature enables users to compare multiple products side-by-side based on attributes such as price, popularity, and sustainability.
### 6.5.2 Test Cases
| TC ID     | Priority | Scenario Description                                                                 |
|-----------|----------|--------------------------------------------------------------------------------------|
| PC.CV.01  | High        | User selects products for comparison, and the system displays a detailed comparison. |
| PC.CV.02  | Medium        | The system shows a warning message when product data for comparison is incomplete or missing. |


## 6.6 UI Interactions (UI)

### 6.6.1 Subfeatures to be tested

#### 6.6.1.1 Chatbot Conversation (UI.CC)
This feature enables users to interact with the system using a conversational interface that supports both text and image inputs. It is designed to provide personalized recommendations and contextual insights in real time.

##### 6.6.1.1.1 Interactive Chat (UI.CC.IC)
Processes text queries, providing clear and relevant responses.

##### 6.6.1.1.2 Multimodal Interaction (UI.CC.MI)
Integrates image uploads with text inputs to refine recommendations.

### 6.6.2 Test Cases

| TC ID         | Priority | Scenario Description                                                                                         |
|---------------|----------|--------------------------------------------------------------------------------------------------------------|
| UI.CC.IC.01   | High     | User sends a valid text query and receives personalized recommendations.                                     |
| UI.CC.IC.02   | Medium   | User submits an ambiguous and/or complex query and the system prompts for clarification and/or simplification. |
| UI.CC.MI.01   | High     | User uploads an image, and the system generates recommendations based on the image context.                  |
| UI.CC.MI.02   | High     | User sends a combined text and image query, and the system processes them to provide integrated recommendations. |

## 6.7 Personalized Recommendation Generation (UI.PR)

### 6.7.1 Subfeatures to be tested

This feature generates tailored product suggestions by processing multimodal inputs text and images—using a RAG framework. It integrates user preferences and current trends to deliver dynamic recommendations.

#### 6.7.1.1 Text-Based Recommendations (UI.PR.TX)
Generates recommendations solely from text inputs.

#### 6.7.1.2 Image-Based Recommendations (UI.PR.IMG)
Processes uploaded images to generate visual recommendations.

### 6.7.2 Test Cases

| TC ID         | Priority | Scenario Description                                                              |
|---------------|----------|-----------------------------------------------------------------------------------|
| UI.PR.TX.01   | High     | User enters a valid text query and receives relevant recommendations.            |
| UI.PR.IMG.01  | High     | User uploads an image and the system returns matching product suggestions.       |


## 6.8 Search and Filter Options (UI.SF)

### 6.8.1 Subfeatures to be tested

This feature allows users to search and filter products using multiple criteria such as price, color, style, category, sustainability metrics, and fabric type, ensuring efficient product discovery.

### 6.8.2 Test Cases

| TC ID      | Priority | Scenario Description                                                                   |
|------------|----------|------------------------------------------------------------------------------------------|
| UI.SF.01   | High     | User enters multiple search criteria and system displays filtered product listings.     |
| UI.SF.02   | Medium   | System shows a 'No Results Found' message when criteria yield no matches.               |

## 6.9 Client-Server Communication (CSC)

### 6.9.1 Subfeatures to be tested

#### 6.9.1.1 API Integration (CS.API) 

 This feature evaluates the reliability and efficiency of communication between the frontend and backend, including external API calls to AI services for embedding generation and trend analysis.

### 6.9.2 Test Cases

| TC ID      | Priority | Scenario Description                                                       |
|------------|----------|-----------------------------------------------------------------------------|
| CS.API.01  | High     | System successfully retrieves trend data from external APIs and integrates it into recommendations. |
| CS.API.02  | Medium   | System handles slow API responses, ensuring no negative impact on user experience. |
| CS.API.03  | High     | System creates and retrieves embeddings using AI services from external API calls. |


# 7. Detailed Test Cases

## 7.1 PRG.TX.01

| **TC_ID**              | PRG.TX.01                                                                                                |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that a registered user can enter a valid text query in the chatbot and receive personalized recommendations. |
| **Priority**           | High                                                                                                     |
| **Estimated Time Needed** | 10 Seconds                                                                                            |
| **Dependency**         | User must be registered and logged in.                                                                   |
| **Setup**              | Ensure the chatbot interface is loaded and the user is logged in.                                        |
| **Procedure**          | [A01] Navigate to the chatbot interface.                                                                 |
|                        | [A02] Enter a valid text query (e.g., "Recommend sustainable cosmetics").                                |
|                        | [A03] Click the "Submit" button or wait for the system to process the query.                             |
|                        | [A04] Verify that the system displays personalized recommendations based on the query.                   |
|                        | [V01] Observe accurate and relevant recommendations.                                                    |
| **Cleanup**            | Log out and clear any session data if needed.                                                            |
                       

## 7.2 PRG.IMG.01

| **TC_ID**              | PRG.IMG.01                                                                                               |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that a registered user can upload an image via the chatbot and receive relevant product recommendations based on the image. |
| **Priority**           | High                                                                                                     |
| **Estimated Time Needed** | 10 Seconds                                                                                            |
| **Dependency**         | User must be registered and logged in; a valid test image must be accessible.                            |
| **Setup**              | Ensure the chatbot interface is active, and the test image file is accessible.                           |
| **Procedure**          | [A01] Navigate to the chatbot interface.                                                                 |
|                        | [A02] Click the "Upload Image" button.                                                                   |
|                        | [A03] Select a valid image file.                                                                         |
|                        | [A04] Optionally add a text prompt for clarification.                                                    |
|                        | [A05] Submit the input and verify that the system processes the image to generate relevant recommendations. |
|                        | [V01] Confirm that the recommendations align with the context of the uploaded image.                     |
| **Cleanup**            | Remove the uploaded image from the session and log out.                                                  |


## 7.3 TR.RT.01

| **TC_ID**              | TR.RT.01                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that users can filter trend data by category (e.g., fashion, cosmetics).                          |
| **Priority**           | High                                                                                                     |
| **Estimated Time Needed** | 8 Seconds                                                                                            |
| **Dependency**         | Trend categories must be predefined.                                                                     |
| **Setup**              | Ensure the trends page is loaded.                                                                        |
| **Procedure**          | [A01] Navigate to the trends page.                                                                       |
|                        | [A02] Select a category filter.                                                                          |
|                        | [A03] Verify that the displayed trends belong to the selected category.                                  |
| **Cleanup**            | Reset the filters.                                                                                       |


## 7.4 UI.CC.MI.02

| **TC_ID**              | UI.CC.MI.02                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the recommendation system processes both text and image inputs together.                       |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 10 Seconds                                                                                                |
| **Dependency**         | Text and image integration must be functional.                                                             |
| **Setup**              | Ensure the chatbot interface supports multimodal inputs.                                                    |
| **Procedure**          | [A01] Enter a text query and upload an image of a jacket.                                                    |
|                        | [A02] Submit the inputs.                                                                                    |
|                        | [V01] Confirm that the recommendations consider both the text and image context.                            |
| **Cleanup**            | Remove the conversation.                                                                                    |

## 7.5 UI.SF.01

| **TC_ID**              | UI.SF.01                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that users can navigate through multiple pages of search results.                                  |
| **Priority**           | Medium                                                                                                     |
| **Estimated Time Needed** | 5 Seconds                                                                                                |
| **Dependency**         | Pagination logic must be implemented.                                                                     |
| **Setup**              | Populate the search database with sufficient data.                                                        |
| **Procedure**          | [A01] Perform a search query with numerous results.                                                       |
|                        | [A02] Navigate to the second page of results.                                                              |
|                        | [V01] Verify that the correct results appear.                                                              |
|                        | [V02] Check navigation to the first and last pages.                                                        |
| **Cleanup**            | None.                                                                                                      |

## 7.6 UI.CC.IC.01

| **TC_ID**              | UI.CC.IC.01                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the recommendations provided by the chatbot are relevant and tailored to the input text query.  |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 6 Seconds                                                                                                |
| **Dependency**         | Recommendation algorithms must be operational.                                                             |
| **Setup**              | Ensure the chatbot interface is active and user is logged in.                                              |
| **Procedure**          | [A01] Navigate to the chatbot interface.                                                                   |
|                        | [A02] Enter specific text queries.                                                                         |
|                        | [A03] Submit the query and observe the recommendations provided.                                            |
|                        | [V01] Verify that the recommendations closely match the input query.                                        |
| **Cleanup**            | Log out of the chatbot session.                                                                             |

## 7.7 UI.CC.IC.02

| **TC_ID**              | UI.CC.IC.02                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the chatbot gracefully handles invalid or unsupported queries, or when the input query is ambiguous. |
| **Priority**           | Medium                                                                                                     |
| **Estimated Time Needed** | 7 Seconds                                                                                                |
| **Dependency**         | Error-handling mechanisms must be active.                                                                  |
| **Setup**              | Ensure the chatbot interface is accessible.                                                                |
| **Procedure**          | [A01] Enter an invalid or ambiguous query.                                                                  |
|                        | [A02] Observe the system response.                                                                          |
|                        | [V01] Verify that the system does not crash, and tries to make sense of the query.                          |
| **Cleanup**            | Clear session data.                                                                                         |


## 7.8 UI.PR.TX.01

| **TC_ID**              | UI.PR.TX.01                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the recommendation engine adapts to user preferences stored in the system.                     |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 15 Seconds                                                                                                |
| **Dependency**         | User preference data must exist in the database.                                                           |
| **Setup**              | Ensure the system has stored user preferences.                                                              |
| **Procedure**          | [A01] Log in to the chatbot and submit a query.                                                             |
|                        | [A02] Observe whether the recommendations align with the user’s preferences.                                |
|                        | [V01] Verify that the recommendations reflect the preferences.                                              |
| **Cleanup**            | None.                                                                                                      |

## 7.9 SFO.MC.01

| **TC_ID**              | SFO.MC.01                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that multiple filter criteria can be applied simultaneously to refine search results.             |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 8 Seconds                                                                                                |
| **Dependency**         | Filter logic must be implemented.                                                                         |
| **Setup**              | Populate the search database with products with diverse attributes.                                        |
| **Procedure**          | [A01] Perform a search query and apply multiple filters.                                                   |
|                        | [A02] Verify that the results match all applied filters.                                                  |
|                        | [V01] Confirm accurate filtering of results.                                                              |
| **Cleanup**            | Reset the filters to default.                                                                              |



## 7.10 TR.RT.01

| **TC_ID**              | TR.RT.01                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the system aggregates accurate trend data from external APIs and displays it to the user.      |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 12 Seconds                                                                                                |
| **Dependency**         | External API integration must be functional.                                                             |
| **Setup**              | Ensure trend data aggregation is enabled and API connections are active.                                  |
| **Procedure**          | [A01] Access the trends page.                                                                             |
|                        | [A02] Verify that data is fetched from external sources.                                                  |
|                        | [V01] Confirm the accuracy and freshness of the displayed trend data.                                      |
| **Cleanup**            | None.                                                                                                      |


## 7.11 UI.CC.IC.01

| **TC_ID**              | UI.CC.IC.01                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the chatbot API processes text queries accurately and returns personalized recommendations.    |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 10 Seconds                                                                                                |
| **Dependency**         | Chatbot API must be running and accessible.                                                                |
| **Setup**              | Ensure the backend API is deployed and the database contains test user data.                                |
| **Procedure**          | [A01] Send a POST request to the chatbot API endpoint with a valid text query.                               |
|                        | [A02] Observe the API response.                                                                             |
|                        | [V01] Verify that the response includes valid recommendations and a 200 HTTP status code.                   |
| **Cleanup**            | Clear test data if required.                                                                                |


## 7.12 UI.CC.MI.01

| **TC_ID**              | UI.CC.MI.01                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the chatbot API processes image inputs and returns recommendations based on image attributes.   |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 12 Seconds                                                                                                |
| **Dependency**         | Image processing service and chatbot API must be operational.                                             |
| **Setup**              | Prepare valid image input and ensure the API endpoint is live.                                              |
| **Procedure**          | [A01] Send a POST request with image data to the chatbot API.                                               |
|                        | [A02] Observe the API response and verify generated recommendations.                                        |
|                        | [V01] Ensure that the response is accurate, complete, and returns a 200 HTTP status code.                   |
| **Cleanup**            | Remove uploaded test images from the system.                                                               |

## 7.13 UI.PR.TX.01

| **TC_ID**              | UI.PR.TX.01                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the API processes text queries and generates tailored recommendations using the RAG framework.   |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 15 Seconds                                                                                                |
| **Dependency**         | Recommendation engine must be functional.                                                                  |
| **Setup**              | Ensure the recommendation engine is active and has access to the product database.                         |
| **Procedure**          | [A01] Submit a valid text query to the recommendation API.                                                  |
|                        | [A02] Verify the relevance of the returned recommendations.                                                 |
|                        | [V01] Confirm the output matches the query intent and requirements.                                         |
| **Cleanup**            | None.                                                                                                      |

## 7.14 UI.PR.IMG.01

| **TC_ID**              | UI.PR.IMG.01                                                                                                 |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the API generates accurate recommendations based on uploaded images.                             |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 15 Seconds                                                                                                |
| **Dependency**         | Image recognition and recommendation systems must be operational.                                          |
| **Setup**              | Ensure the backend services for image analysis are active.                                                  |
| **Procedure**          | [A01] Upload a test image through the recommendation API.                                                   |
|                        | [A02] Observe the recommendations returned.                                                                 |
|                        | [V01] Verify that the results are relevant and accurate.                                                    |
| **Cleanup**            | Delete test data from the system.                                                                           |

## 7.15 UM.AD.01

| **TC_ID**              | UM.AD.01                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the user registration API enforces input validation.                                          |
| **Priority**           | Medium                                                                                                     |
| **Estimated Time Needed** | 10 Seconds                                                                                                  |
| **Dependency**         | User validation logic must be implemented.                                                                |
| **Setup**              | Ensure the user registration API endpoint is live.                                                       |
| **Procedure**          | [A01] Submit an invalid POST request (e.g., missing required fields like email or password).               |
|                        | [A02] Verify that the API returns a 400 HTTP status code and appropriate validation errors.                |
|                        | [V01] Repeat with valid inputs and confirm successful registration.                                        |
| **Cleanup**            | Delete test user data.                                                                                   |



## 7.16 TR.RT.02

| **TC_ID**              | TR.RT.02                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the trend data API fetches and returns up-to-date data from external sources.                 |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 10 Seconds                                                                                               |
| **Dependency**         | External APIs and trend aggregation services must be operational.                                         |
| **Setup**              | Ensure API connections to external trend sources are active.                                              |
| **Procedure**          | [A01] Send a GET request to the trend API.                                                                |
|                        | [A02] Verify that the response contains the latest data with accurate timestamps.                          |
|                        | [V01] Confirm that the response returns a 200 HTTP status code.                                           |
| **Cleanup**            | None.                                                                                                      |

## 7.17 SFO.MC.01

| **TC_ID**              | SFO.MC.01                                                                                                 |
|------------------------|----------------------------------------------------------------------------------------------------------|
| **Purpose**            | Verify that the API supports multiple filter criteria for product searches.                               |
| **Priority**           | High                                                                                                       |
| **Estimated Time Needed** | 10 Seconds                                                                                                |
| **Dependency**         | Product search filters must be implemented.                                                               |
| **Setup**              | Populate the product database with test data.                                                             |
| **Procedure**          | [A01] Send a GET request to the search API with multiple filter parameters.                               |
|                        | [A02] Verify that the results match the applied filters.                                                  |
|                        | [V01] Ensure that the results are accurate and sorted correctly.                                           |
| **Cleanup**            | None.                                                                                                      |
