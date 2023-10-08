> # Document Revision History
#### 2023.10.08 ver 0.00

***
> # System Architecture
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/backendArchitectureHorizontal.jpg?raw=true)
Our backend is hosted on AWS and is divided into three main components
1. Authentication: AWS Cognito is used for user authentication.
2. Database (DB): Django framework is utilized on AWS EC2, with PostgreSQL on AWS RDS.
3. AI Model Serving: AWS SageMaker is employed to deploy AI models, and OpenSearch is integrated for search functionality using cosine similarity on AI model outputs."

## MVVM
### View Details
### Model Details
Here is Entity-Relationship diagram for model design.

![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/dbschema.png?raw=true)

Rectangle stands for an entity set, diamond stands for ML/DL Models which are needed to get item list result of user's query. PK stands for primary key, and FK stands for foreign key. Underlined attributes in entity sets are the primary key. There is a line connecting each entity, whether it is one-to-one or one-to-many relationship.

> # Implementation Details
## Frontend Details
## Backend Details
| APIs | get | post | put | delete |
| --- | --- | --- | --- | --- |
| api/user/sign_up | X | Create new user | X | X |
| api/user/signup_dupcheck/ | X | Check if username and nickname exists | X | X |
| api/user/signin/ | X | Login | X | X |
| api/user/signout/ | Log out | X | X | X |
| api/user/user_info | Get User info | X | Edit User info | X |
| api/item/item_info | Get Item info | X | X | X |
| api/item/item_search_log | Get Item Search Keyword Log | X | X | X |
| api/search/catalog/ | Get Items | X | X | X |
| api/search/chatbot/ | Get Items and gpt answer | X | X | X |
| api/history/ | Get search history | X | X | X |
| api/history/detail | Get chatroom or search catalog | X | X | Delete chatroom or search catalog |
## ML/DL model Details
#### 1. FashionClip Model
#### 2. GPT Model 

> # Implementation Plan

> # Testing Plan
For testing, we decided to use BDD(Behavior-Driven-Design). We aim to achieve the code coverage over 90%.
## Unit testing
Every component and module should be tested. In each sprint, we would test implemented modules with following frameworks. 
* Django : we will use python.unittest framework
* Kotlin : we will use Kotlin testing library (e.g. junit)
## Functional Testing
Each API(backends) and View(frontends) should be tested. We will create mock data for models, including User, SearchLog, ChatLog, and ML/DL models. Each feature will be tested based on user story scenario. Mock will be used to replicate interaction with backend.
## Integration 
* All user stories should be covered.