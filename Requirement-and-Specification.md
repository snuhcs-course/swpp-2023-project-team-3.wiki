# 1. Document Revision History
| Date | Version | Details
|--|--|--|
| 2023.10.08 | ver 1.0 | inital document |
| 2023.10.22 | ver 1.1 | add user story and non-functional requirements |

# 2. Project Abstract
Online shopping provides users with the convenience of browsing and searching through numerous items of various styles and categories without the need to invest time and effort in physically moving around a physical store. However, a new challenge has emerged, as it falls upon the user to formulate queries that lead them to their desired product (Hirsch et al). Traditional search engines primarily rely on tags and text-based filtering, which can make it difficult for users to express their product preferences effectively. Recognizing this issue, previous research has proposed solutions such as natural language search through conversation. Guo et al introduced conversational search for fashion items, as it enables users to receive feedback and formulate queries using comparatives like "longer" or "a deeper blue." Additionally, certain online shopping commerce sites, like FarFetch, support natural language queries such as "white blouse" without the need to toggle filter buttons.  
We present "Try-tri," a fashion search application that allows users to search for FarFetch items using both abstract natural language and conversational bots. By integrating a fine-tuned GPT model with the FashionCLIP model, our system can process detailed queries as well as abstract ones like "summer style" or "balletcore." Users can choose between traditional grid search and conversational search, depending on whether they prioritize efficiency or variety. This application addresses the limitations of current fashion search engines by bridging the gap between natural language queries and abstract concepts, making it easier for users to discover the perfect items. Furthermore, for users unsure about their search terms, a chatbot-driven search engine permits iterative query refinement until they are satisfied. This app caters to a diverse user base but primarily targets fashion enthusiasts who seek unique fashion items but may not possess an in-depth knowledge of fashion terminology

### References
1. Guo, Xiaoxiao et al. “Dialog-based Interactive Image Retrieval.” Neural Information Processing Systems (2018).
2. Hirsch, Sharon et al. “Query Reformulation in E-Commerce Search.” Proceedings of the 43rd International ACM SIGIR Conference on Research and Development in Information Retrieval (2020): n. pag.

<br/>

# 3. Customer
The primary target user for the "Try-tri" fashion search app consists of users who are passionate about fashion but have limited familiarity with fashion terminology and are seeking to discover unique fashion items.

<br/>

# 4. Competitive Landscape
| Feature/Characteristic | [Farfetch](https://www.farfetch.com/kr/shopping/women/items.aspx)  | [Lykdat](https://lykdat.com/) | Our App |
| --- | --- | --- | --- |
| Fashion Product Search by Natural Language | O | O | O |
| Query Preprocessing | X | X | O |
| Chatbot Search Engine | X | X | O |

There are [examples](https://jasoren.com/burberry-victorias-secret-tommy-hilfiger-how-major-fashion-retailers-experiment-with-chatbots/) of where individual brands support chatbot search through Facebook messenger, though they are not an application. 

<br/>

# 5. Functional Requirements

## 5.1 USER STORY

| User Story | User Story Description | Acceptance Criteria |
| --- | --- | --- |
| User Story 1: Searching for Specific Fashion Items | As a registered user (Fashion Enthusiast), I want to search for specific fashion items using natural language queries, since I do not have a complete understanding of fashion terminology. | - Given I am on the app's homepage, When I enter a search query like "red summer dress" or a more abstract query like "vintage style" and submit it, Then I should see a list of search results matching my query. |
| User Story 2: Conversational Fashion Inspiration | As a registered user (Fashion Enthusiast), I want a convenient way of searching for fashion items using a chatbot. Also, using the chatbot, I want to be able to refine my query by getting help from the chatbot agent. | - Given I select the conversational search option, When I provide information like "I need a formal outfit for a party" in the chat with the bot, Then the bot should respond with fashion suggestions for a formal party outfit. |
| User Story 3: User Assistance in Query Formulation | As a registered user (Fashion Enthusiast), I want the app to provide me with alternative search terms and refined queries, so that I can find more accurate fashion items. | - When I submit the query, Then the app should display a message suggesting alternative search terms based on my original query. |
| User Story 4: User Login | As a user, I want to be able to log in to my account. | - When I provide valid login credentials on the login page and click "Log In," Then I should be granted access to my account. |
| User Story 5: User Logout | As a user, I want to be able to log out of my account. | - When I click the "Log Out" option while logged in, Then I should be logged out and redirected to the login page. |
| User Story 6: Account Creation | As a user, I want to be able to create a new account. | - When I fill out the signup form and click "Create Account," Then a new account should be created, and I should be redirected to the login page. |
| User Story 7: Auto-Login | As a user, I want the option for "auto-login" to be available. | - When I enable the "auto-login" option, Then I should be automatically logged into the app during subsequent visits without re-entering login credentials. |
| User Story 8: Password Recovery | As a user, I want the ability to recover my password if forgotten. | - When I request a password recovery link via email and set a new password, Then I should regain access to my account. |

## 5.2 USE CASES


**5.2.1 Use Case 1: Searching for a Specific Fashion Item**

| Component | Description |
| --- | --- |
| Goal | Allow users to search for a specific fashion item. |
| Actor | Registered Users (Fashion Enthusiasts) |
| Pre-conditions | User is logged in and the app is open. |
| Main Scenario | 1. User enters a search query (e.g., "white blouse"). |
|  | 2. The system processes the query. |
|  | 3. The system displays search results matching the query. |
|  | 4. User can browse through the search results. |
|  | 5. User can view details of an item and make a purchase. |
| Extensions | - If no matching results are found, the system informs the user and suggests alternative search terms. |
|  | - If there is a technical issue, the system displays an error message and allows the user to retry the search. |

**5.2.2 Use Case 2: Conversational Search**

| Component | Description |
| --- | --- |
| Goal | Enable users to have a conversation with a chatbot to discover fashion inspiration. |
| Actor | Registered Users (Fashion Enthusiasts) |
| Pre-conditions | User is logged in and the app is open. |
| Main Scenario | 1. User selects the conversational search option. |
|  | 2. The chatbot asks the user for fashion preferences. |
|  | 3. User provides information, such as style, occasion, or mood (e.g., "I want a casual summer outfit"). |
|  | 4. The chatbot generates fashion suggestions based on user input. |
|  | 5. User can explore and save the suggested fashion items. |
| Extensions | - If the chatbot cannot understand the user's input, it asks for clarification. |
|  | - If the user is not satisfied with the suggestions, they can refine their preferences in the conversation. |

<br/>

# 6. Non-functional Requirements
| Non-functional Requirement | Details |
|:--------:| :-------------|
| 1. Toggle Filtering | Although many current online shops provide filtering by using buttons or toggle bars, this is not the main goal of our app. Our system goal is to help users by filtering using natural queries and GPT refinement, so these features will not be supported. |
| 2. In-app Purchase | Our system is close to a search engine more than a store. We help users to refine their queries and make decisions rather than the actual process of buying. Instead, when the user clicks on a link, they will be led to an online store. |

<br/>

# 7. User Interface
## **7.1 Workflow**

![image](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/viewFlow_crop.jpg?raw=true)

## **7.2 VIEW**

<div style='display : flex; justidy-content : center; align-item : center;'>
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/view_launch.png?raw=true" width="30%" style="margin-right : 5%">
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/view_home.png?raw=true" width="30%" style="margin-right : 5%">
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/view_chatbot%20search.png?raw=true" width="30%">
</div>


### 7.2.1 Initialize
- Starting page
### 7.2.2 Login
- The starting screen where users can log in to the app or create an account.
- Social login is alse available.
### 7.2.3 Home Tab
- Showcasing the latest fashion trends, suggestions, and popular items.
-  users can choose one of the following searching options(Conversational Search / Grid Search)
### 7.2.4 Grid Search Page
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/searchGridView.png?raw=true" width="30%">

- This page serves as the central hub for users to search for fashion products and create new queries.

- Users can perform the following steps:<br/>
1. **Query Input:** Users can input search terms or filters into the search bar.
2. **GPT-Powered Enhancement:** As users input their queries, the GPT model can analyze the input and suggest improved search queries. These enhanced queries help users find the desired products more accurately.
3. **Display Search Results:** Based on the entered or enhanced query, search results are displayed below in a grid format. Each search result includes product images, descriptions, and prices, allowing users to select the items they desire.

### 7.2.5 My Page Tab
- Show user email, nickname.
- Show a button where user can turn on/off gpt guidance.

### 7.2.6 Sign Up Page
- Input : email, id, nickname, password, gender, age
### 7.2.7 Chat Search Page
- A page where users can interact with a chatbot in a conversational manner to get fashion ideas or refine search results.
- The chatbot accepts search queries in natural language and provides responses.
### 7.2.8 Item Page
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/itemView.png?raw=true" width="30%">

- A page where users can view detailed information about specific fashion items. Users can check product images, descriptions, prices.
- When they click the purchase button, they are directed to other available purchase sites.
### 7.2.10 Search history tab
- A page where users can view their previous search history. Users can review past search queries and conduct searches again.
