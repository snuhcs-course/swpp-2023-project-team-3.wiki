# Document Revision History
| Date | Version | Details
|--|--|--|
| 2023.10.08 | ver 1.0 | inital document |
| 2023.10.22 | ver 1.1 | update frontend, backend details & add quantitative query testing results |
| 2023.11.05 | ver 1.2 | update backend details & api |
| 2023.11.19 | ver 1.3 | update backend unit test details |
| 2023.12.03 | ver 1.4 | update api docs |
| 2023.12.10 | ver 1.5 | finalize Docs |

# System Architecture
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/backendArchitectureHorizontal_new.png?raw=true)
Our backend is hosted on AWS and is divided into three main components
1. Authentication: Django Rest Framework(DRF) is used for user authentication.
2. Database (DB): Django framework is utilized on AWS EC2, with PostgreSQL as DBMS and AWS RDS as DB.
3. AI Model Serving: AWS SageMaker is employed to deploy AI models, and API Gateway and Lambda is integrated for api endpoint to invoke AWS SageMaker Endpoint.

<br>

<strong>💡 The Reason of the System Architecture</strong><br>
We use Django with PostgreSQL as our database management system, allowing flexible schema management. For our models, we build Docker images, upload them to Amazon Elastic Container Registry (ECR), and load the images through the SageMaker endpoint. This approach is chosen because we focus on inference-only models, and dealing with dependencies can be challenging for full model creation within SageMaker. ECR simplifies version control and management of the chosen model, making it a suitable component of our backend architecture.

# Frontend Details
## View Flow
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/viewFlow_crop.jpg?raw=true)
1. Home Tab
    * Allows the user to type a natural language query into the search bar. 
    * There are two search modes: 'grid search mode', 'chat search mode'.
    * The user can toggle the top button to choose which mode he/she wishes to continue the search in. 
    * If the user navigates from a previous search session to the home tab using the bottom tab bar, a new search session will start. 

2. Grid Search Page (search/catalog)
    * Assists the search process by showing the resulting items in grid format. 
    * A fine-tuned gpt model will reformulate and refine the user query into more fashion keyword inclusive query.
    * The user can see the refined gpt query, and click a button to remove it. 
    * The user can see the item image, brand, title and price. 
    * The user can also see a similarity score scale called 'Fitness', which shows how similar the item is to the search query. 
    * By clicking on the individual item, the user can navigate to the specific item page. 

3. Chat Search Page (search/chatbot)
    * If the user wants to do a more time-efficient and concise search, and give feedback to the reformulation of the query, the chat search page assists the user. 
    * The user can send messages containing their query to the fine-tuned gpt chatbot. 
    * The chatbot will refine the query, and give the top 3 to 5 most related items. 
    * If the user wants to refine the query in a different direction, he/she can give feedback. 

4. Search History Tab (/history, /history/detail)
    * The user can see previous sessions, and open a new search session. 
    * By clicking on the 'resume session' button on the search session cell, the user can restart the search, where the app will navigate to a search tab, depending on whether the type was chat or grid.
    * The user can also get the first search query, and the top 3-5 items from the last query, to understand what the search session was about.
    * When clicking on the item cell, the user will be navigated to the individual item page. 

5. Item Page (item/item_info, item/item_search/log)
    * When the user clicks on the item cell from a chat or grid search view, the user will be navigated to the individual item page. 
    * The user will be able to see multiple images, with detailed item information. 
    * The user item information includes item name, brand, price, and a natural language text description. 
    * The user will also be able to see other user's queries used when navigating to the specific item. 

4. My Page Tab (user/user_info, user/signout)
    * This page shows the user email, nickname. 
    * The user can also change passwords, and turn on/off the gpt query guidance used in the grid search page.
    * The user can logout and delete their account. 

5. Login Page (user/signin)
    * The user can login using id and password. 
    * The user can also navigate to the sign up page. 

6. Sign Up Page (user/sign_up, user/signup_dupcheck)
    * The user can sign up using email, id, nickname, password, gender, and age. 
    * We take user gender as to help the search session.
    
## Frontend Class Diagram
Here are the relations and variables of the frontend components (classes). We represent inheritance, composition using UML notations. Normal arrows show the transition of views. 
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/frontEndClassDiagram.jpg?raw=true)

# Backend
## Backend Class Diagam
Here is the class diagram of Django Project Tryot. The relations between the class Model and class Serializer is shown on the diagram with UML notations. 

![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/Backend_class_diagram.jpg?raw=true)

## Model Details
Here is Entity-Relationship diagram for model design.

![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/dbschema.jpg?raw=true)

Rectangle stands for an entity set, PK stands for primary key, and FK stands for foreign key. Underlined attributes in entity sets are the primary key. There is a line connecting each entity, whether it is one-to-one or one-to-many relationship.

## Backend Details
| APIs | get | post | put | delete |
| --- | --- | --- | --- | --- |
| api/user/register | X | Create new user / Check if username and email etc exists | X | X |
| api/user/login/ | X | Login | X | X |
| api/user/logout/ | X | Log out | X | X |
| api/user/token-check/\<str:token\> | Check if Token is available | X | X | X|
| api/user/user_info/\<str:pk> | Get User info | X | Edit User info | X |
| api/user/change-password/ | X | X | Edit User Password | X |
| api/item/item-info/ | Get Item info | X | X | X |
| api/history/detail/\<str:user\> | Get chatroom or search catalog | X | X | Delete chatroom or search catalog |
| api/history/chat/\<str:pk\> | Get all the chatLog | X | X | X |
| api/history/search-item-record/ | X | Save Item Search Record | X | X |
| api/history/chat-record/ | X | Save Chat Record | X | X |
| api/history/search-record/ | X | Save Search Record | X | X |
| api/history/item-click-view/\<str:user\> | Get Clicked Items | X | X | X |
| api/chatbot/invocations | X | Chat init | X | X |
| api/catalog/invocations | X | Search Items | X | X |

1\. user 

1-1\. register
- Endpoint : /user/register
- Request (`POST`)
    ```TypeScript
    {
        "username": string,
        "email": string,
        "password": string,
        "nickname": string,
        "gender": "M" | "F",
        "age": number
    }
    ```
- Response
    - Status : `200 ok`

        ```TypeScript
        {
            "id": number,
            "username": string,
            "email": string,
            "nickname": string,
            "gender": "M" | "F",
            "age": number
        }
        ```
    - Status : `400 Bad Request`
    
1-2\. login
- Endpoint : /user/login
- Request (`POST`)
    ```TypeScript
    {
   	    "username": string,
	    "password" : string
    }
    ```
- Response
    - Status : `200 ok`

        ```TypeScript
        {
            "id": number,
            "username": string,
            "email": string,
            "nickname": string,
            "gender": "M" | "F",
            "age": number,
            "token": string
        }
        ```

1-3\. logout
- Endpoint : /user/logout
- Request (`POST`)
    ```TypeScript
       header {
            "Authorization" : "Token YOUR_TOKEN_GOES_HERE"
        }
    ```
- Response
    - Status : `200 ok`

        ```TypeScript
        {
            "message": "Successfully logged out."
        }
        ```

1-4\. token check
- Endpoint : /user/token-check/`YOUR_TOKEN_GOES_HERE`
- Request (`GET`)
- Response
    - Status : `200 ok`

        ```TypeScript
        {
            "id": number,
            "username": string,
            "email": string,
            "nickname": string,
            "gender": "M" | "F",
            "age": number
        }
        ```

1-5\. user info
- Endpoint : /user/user_info/`<str:pk>`
- Request (`GET`)
- Response
    - Status : `200 ok`

        ```TypeScript
        {
            "id": number,
            "username": string,
            "email": string,
            "nickname": string,
            "gender": "M" | "F",
            "age": number
        }
        ```
1-6\. change password
- Endpoint : /user/change-password
- Request (`put`)
    ```TypeScript
        header {
            "Authorization" : "Token YOUR_TOKEN_GOES_HERE"
        }

        body{
            "user_id" : number,
            "old_password" : string?,
            "new_password" : string?
        }
    ```
- Response
    - Status : `400_BAD_REQUEST`

        ```TypeScript
        {
            "old_password": {
                "old_password": "Old password is not correct"
            }
        }
        ```
    - Status : `200 ok`

        ```TypeScript
        {
            "id": number,
            "username": string,
            "email": string,
            "nickname": string,
            "gender": "M" | "F",
            "age": number,
            "token": string
        }
        ```
    
2\. item

2-1\. item_info
- Endpoint: /item/item-info/\<item id\>
- Request (`GET`)
- Response
  - Status : `200 ok`

    ```TypeScript
        {
            "id": number,
            "search_query_istory": List,
            "name": string,
            "description": string,
            "price": decimal string,
            "image_url": List(url),
            "order_url": url,
            "gender": "F" | "M" | "U",
            "material": List(string),
            "color": List(string),
            "brand": {
                "id": number,
                "name": string
            },
            "category": List(
                    {
                        "id": number,
                        "name": string,
                        "parent": {
                            "id": number,
                            "name": string,
                            "parent": {
                                "id": number,
                                "name": string,
                                "parent": null
                            }
                        }
                    }
                )
        }
    ```
    
  - Status : `404 Not Found`

    ```TypeScript
        {
            "detail": "Not found."
        }
    ```

3\. history

3-1\. query history
- Endpoint: /history/detail/\<user id\>
- Request (`GET`)
- Response
  - Status : `200 OK`

    ```TypeScript
        [
        {
            "id": number,
            "user": number,
            "query": string,
            "gpt_query1": string,
            "gpt_query2": string,
            "gpt_query3": string,
            "is_deleted": boolean,
            "timestamp": Date,
            "items": [string]
        },
        {
            "id": number,
            "user": number,
            "summary": string,
            "is_deleted": boolean,
            "timestamp": Date
        }
        ]
    ```

3-2\. chat
- Endpoint: /history/chat/\<chatroom id\>
- Request (`GET`)
- Response
  - Status : `200 OK`

    ```TypeScript
        {
            "id": number,
            "user": number,
            "summary": string,
            "is_deleted": boolean,
            "timestamp": date,
            "user_chat": [
                {
                    "id": number,
                    "gpt_chat": [
                        {
                            "id": number,
                            "answer": string,
                            "is_deleted": boolean,
                            "timestamp": date,
                            "user_chat": number,
                            "gpt_query1": string,
                            "gpt_query2": string,
                            "gpt_query3": string,
                        }
                    ],
                    "query": string,
                    "is_deleted": boolean,
                    "timestamp": date,
                    "log": number,
                    "items": [ number ]
                }
            ]
        }
    ```


3-3\. search item record
- Endpoint : /history/search-item-record/
- Request (`POST`)
    ```TypeScript
        {
            "item": int,
            "search": int,
            "similarirty": float,
        }
    ```
- Response
    - Status : `201 ok`
    - Status : `400 Bad Request`

3-4\. chat record
- Endpoint : /history/chat-record/
- Request (`POST`)
    ```TypeScript
        {
            "user": number,
            "items" : String[],
            "answer" : String,
            "query" : String,
            "summary": string,
            "chatroom"? : String
        }
    ```
- Response
    - Status : `201 ok`

    ```TypeScript
        {
            "chatroom_id" : int,
        }
    ``` 
    - Status : `400 Bad Request`

3-5\. search record
- Endpoint : /history/search-record/
- Request (`POST`)

    ```TypeScript
        {
            "user": number,
            "items" : String[],
            "query" : String,
            "gpt_query1" : String | null,
            "gpt_query1" : String | null,
            "gpt_query1" : String | null,
        }
    ```
- Response
    - Status : `201 ok`

    ```TypeScript
        {
            "user_id" : int, 
            "log_id":int
        }
    ```

3-6\. item click view
- Endpoint : /history/item-click-view/\<user id\>
- Response
    - Status : `200 ok`

    ```TypeScript
        [
            {
                "search" : number, 
                "item":number,
                "similarity" : float
            }
        ]
    ```
    

4\. Model

4-1\. chat bot
- Endpoint : /chatbot/invocations
- Request (`POST`)
    ```TypeScript
    {
        "user": number,
        "chatroom": number,
        "query": string,
    }
    ```
- Response
    - Status : `200 ok`

4-2\. catalog search
- Endpoint : /catalog/invocations
- Request (`POST`)
    ```TypeScript
        {
            "user_id":number,
	        "text": string //user query in raw text
        }
    ```
- Response
    - Status : `200 ok`

    ```TypeScript
        {
            "user_id": number,
            "log_id": num
            "text" : String[],
            "items": {
                "query" : {int:float, int:float, ...},
                "gpt_query1" : {int:float, int:float, ...},
                "gpt_query2" : {int:float, int:float, ...},
                "gpt_query3" : {int:float, int:float, ...} 
            },
            "timestamp":number
        }
    ```
    - Status : `400`

    ```TypeScript
        {
            "errorMessage":"Your query is not related to Fashion."
        }
    ```
    - Status : `424`

    ```TypeScript
        {
            "errorMessage":"GPT is not available, please turn it off."
        }
    ```
    - Status : `500`

    ```TypeScript
        {
            "errorMessage":"Internal Server is not working."
        }
    ```
    
        

# ML/DL model Details
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/keyfeatures.png?raw=true)
#### 1. Search Engine

The user can search with abstract everyday natural language, be it 'back to school look' or 'Y2K style'. Then behind the scene, GPT converts this into directly queriable keywords that are more technically fashion-oriented and totally unambiguous, such as 'black velvet' and 'patterned wide-leg jeans'. Then we compute the text embeddings of converted fashion items, after which the most relevant clothing items in the database are retrieved, based on the text-image aligned embedding space pre-computed by our FashionCLIP model.
#### 2. Chatbot Search 

To enhance user experience, Triot offers chatbot search as well. Users can switch between search bar mode and chatbot mode with the toggle button located in the home. Some of the key differences between using a chatbot and a search bar is that the former enables conversational search. That is, the previous query inputs are stored in 'memory' and users can gradually direct their conversation to get more accurate search inputs.

Each call to a GPT model is independent, which means that we need internal logic to store previous conversations.
To provide such chat-like experience, we utilize the LangChain library, which facilitates setting context for GPT by managing prompts.

Below is an example of formatted prompt we feed into our GPT model.

````bash
> Entering new LLMChain chain...
Prompt after formatting:
System: 
            You are a helpful and friendly chatbot designed to help humans with shopping the fashion items they want.
            The human will talk to you in the hope that you will suggest detailed and concrete fashion items that suits his/her needs.
            Your output should be of a json format as follows.
            
System: The output should be a markdown code snippet formatted in the following schema, including the leading and trailing "```json" and "```":

```json
{
        "answer": string  // Answer to the human's question. This is the only part that will be visible to the human.
        "summary": string  // A short phrase that can encapsulate what the human wants
        "fashion_items": list  // list of fashion items generated in your answer above to the human. separated by commas, surrounded with brackets.
}
```
System: 
            Never give an answer if the user asks you questions other than Fashion domain!
            Your output should always be of a json format with the three keys "answer", "summary" and "fashion_items" as specified below, no matter the human input.
            Do not output anything other than the specified json markdown snippet code.
            You must output following the specified json format.
            The fashion item suggestions you give to the user:
            - will be used to search our fashion database (Farfetch).
            - Our Farfetch dataset only includes women's fashion items in the following categories: coats, denims, dresses, jackets, knitwear, skirts, tops, or trousers.
            - Prioritize general and relatable fashion items available on Farfetch; avoid specific brand names.
            - Exclude items that do not exist on Farfetch, fall outside the specified categories, or are not women's clothing for user relevance.
            - The goal is to provide practical and relevant fashion suggestions 
Human: Im going out on a date with my boyfriend, what should i wear
AI: {"answer": "For a date, you might want to consider wearing a floral midi dress, a denim jacket, and ankle boots.", "summary": null, "fashion_items": ["floral midi dress", "denim jacket", "ankle boots"]}
> Finished chain.
````
```bash
AI: {"answer": "For a date, you might want to consider wearing a floral midi dress, a denim jacket, and ankle boots.", "summary": null, "fashion_items": ["floral midi dress", "denim jacket", "ankle boots"]}
```
#### 3. ML Dataset
We use data crawled from [FarFetch](farfetch.com) as the dataset. They are displayed as shoppable items in our shopping catalogue, and in turn used at inference time with FashionCLIP as well.

The dataset consists of a diverse range of fashion items for both men and women, ranging from skirts, jackets, denims to trousers.

For example, one skirt item from our dataset is as such:

<img src="https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/farfetch-skirt.jpg?raw=true" width="20%">

The corresponding row in file dresses_description.csv is:
| id       | shortDescription           | description                                                                                                                                                                             | categories                                | gender | imageUrl                                                                                                                                                       | brandName            | seasonCode | materials           | colors                       |
| -------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------- | ------------------- | ---------------------------- |
| 20843282 | Genie abstract-print dress | Genie abstract-print dress from Margherita Maccapani featuring black/multicolour, stretch-design, abstract pattern print, high neck, extra-long sleeves, straight hem and thigh-length. | Women, Clothing, Dresses, Evening Dresses | Woman  | [https://cdn-images.farfetch-contents.com/20/84/32/82/20843282_50723117_54.jpg](https://cdn-images.farfetch-contents.com/20/84/32/82/20843282_50723117_54.jpg) | Margherita MACCAPANI | AW23       | Elastane, Polyamide | Black, Blue, S9F1 MULTICOLOR |

# Query Testing
## GPT response example
We have conducted both quantitative and qualitative comparison between natural language query examples and their GPT-refined counterparts.

Below shows the prompt we fed into our GPT `gpt-3.5-turbo-instruct` model, the query and its corresponding output.

```python
prompt = '''[SYSTEM]: Your model is tasked with two primary goals: Classification and Fashion Translation.

1. Classification:
    - Determine whether the user input is fashion-relevant.
    - Output 1 for explicit fashion queries and also for seemingly abstract words that can be translated into fashion items; otherwise, output 0.
    - Precision in classification is crucial for meaningful responses.

2. Fashion Translation:
    - Translate the user input into a list of fashion items if the classification result is 1.
    - Include similar items for specific fashion mentions.
    - For abstract queries, capture the essence and style realistically.
    - Ensure the list reflects current fashion trends from Farfetch and is free from overly imaginative items.
    Important Note:
        - The generated list will be used to search our fashion database (Farfetch).
        - Our Farfetch dataset only includes women's fashion items in the following categories: coats, denims, dresses, jackets, knitwear, skirts, tops, or trousers.
        - Prioritize general and relatable fashion items available on Farfetch; avoid specific brand names.
        - Exclude items that do not exist on Farfetch, fall outside the specified categories, or are not women's clothing for user relevance.
        - The goal is to provide practical and relevant fashion suggestions aligned with Farfetchs inventory, enhancing the user's fashion experience.

Output Format:
    - Response format: [Classification Result], Fashion Item 1, Fashion Item 2, ...
    - Classification Result: 1 for fashion-relevant, 0 for not.
    - Each fashion item should be descriptive (more than 4 words, less than 70 tokens).
    - Adhering strictly to this format is vital for clarity and consistency.

Avoid Unnecessary Information:
    - Exclude phrases like 'Sorry, I don't understand.'
    - Keep the response focused on fashion-related content.

Examples:

[USER]: Timeless elegance in fashion
[ASSISTANT]: 1, Timeless Trench Coat, Structured Denim Jacket, Floral Print Midi Dress, Oversized Cashmere Knit Sweater, Pleated Hobble Skirt, Embellished Chiffon Blouse

[USER]: Striped T-shirt
[ASSISTANT]: 1, Striped Short-Sleeved T-shirt, Striped Long Sleeve Top, Striped Long-Sleeved Cropped T-shirt

[USER]: Astronomy and celestial phenomena
[ASSISTANT]: 0

[USER]: Taylor Swift
[ASSISTANT]: 1, Textured Silver Sequin Dress, Mesh Ruffles Frill Blouse, Distressed Skinny Denim Jeans, Layered Tulle Textured Skirts

Ensure precise classification and offer practical fashion suggestions to enhance the user's experience with the fashion database.
'''
query = "dark academia"
print(gpt.get_response(query).choices[0].text.strip())
```
```bash
Houndstooth Cashmere Jacket, Textured Tweed Blazer, Herringbone Wool Blazer, Tan Wide Leg Trousers, Burgundy Polo Neck Jumper, Tartan Check Skirt.
```
## Comparison between original and GPT-refined queries
### Quantitative Approach
Likewise, for the list of example queries of two categories&mdash;`abstract.txt`, `nonabstract.txt`&mdash;we have generated their corresponding GPT-refined queries for comparison. Each category is made up of 50 queries.
```
# abstract.txt
"Timeless elegance in fashion"
...
# nonabstract.txt
"Black leather biker jacket"
...
```
For each query, GPT returns a list of around 6 to 7 relevant fashion items.
```
# gpt-3.5-turbo-instruct-abstract.txt
1: Timeless Trench Coat, Structured Denim Jacket, Floral Print Midi Dress, Oversized Cashmere Knit Sweater, Pleated Hobble Skirt, Embellished Chiffon Blouse
...
# gpt-3.5-turbo-instruct-nonabstract.txt
1: Black Leather Motorcycle Jacket, Slim-Fit Black Leather Biker Jacket, Quilted Leather Biker Jacket, Double Buckle Leather Biker Jacket, Cropped Leather Biker Jacket.
...
```
Then we compute `top_five_similarity` for each queries.
```python
def get_top_five_similarity(query):
    # Encode the query text to get a text embedding
    text_embedding = encode_text(query)
    
    item_df, image_embeddings = load_imgVector()
    image_embeddings = image_embeddings/np.linalg.norm(image_embeddings, ord=2, axis=-1, keepdims=True)
    text_embedding = text_embedding/np.linalg.norm(text_embedding, ord=2, axis=-1, keepdims=True)
    
    similarities = np.dot(text_embedding, image_embeddings.T)

    id_sim_set = item_df[["id"]]
    id_sim_set = id_sim_set.assign(sim=similarities[0])

    id_sim_set.sort_values(by='sim', ascending=False, ignore_index=True, inplace=True)
    
    return np.array(id_sim_set["sim"][:5]).mean()
```
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/abstract_top_five_sim.jpg?raw=true)
![](https://github.com/snuhcs-course/swpp-2023-project-team-3/blob/main/docs/images/nonabstract_top_five_sim.jpg?raw=true)


We can observe that GPT-refining is effective in making queries more concrete and fashion-relevant especially for the case of abstract queries.

# Testing Plan
For testing, we decided to use BDD(Behavior-Driven-Design). 
## Unit testing
Every component and module should be tested. In each sprint, we would test implemented modules with following frameworks. 
## Backend testing with Django test module
### 1. User authentication and account management 
#### class UsersTestCase
- Tests the creation and registration of a user, checking for proper attribute setting.
- Validates user login with both username and email.
- Manages user tokens for subsequent authenticated requests.
- Retrieves user information and performs account deletion.
- Tests password change functionality.
- Ensures proper logout with token validation.
- Validates user tokens to maintain session integrity.
- Tests the User model's string representation for expected output.

#### Coverage Information 
| File                  | Stmts | Miss | Cover |
|-----------------------|-------|------|-------|
| users/admin.py        |   3   |   0  |  100% |
| users/apps.py         |   4   |   0  |  100% |
| users/models.py       |  12   |   0  |  100% |
| users/serializers.py  |  28   |   1  |   96% |
| users/tests.py        |  80   |   0  |  100% |
| users/urls.py         |   3   |   0  |  100% |
| users/views.py        |  96   |   5  |   84% |
| ---                   |  ---  | ---  |  ---  |
| **Total**             |  226  |  16  |   93% |

### 2. Retrieving Item Information
#### class ItemTestCase
- Creates instances of Brand, Category, and Item models.
- Saves the instances to the database.
- Associates the created categories with the item.
- Sends a GET request to the `/items/item-info/<item_id>/` endpoint.
- Checks if the response status code is 200.

#### Coverage Information

| File                | Stmts | Miss | Cover |
|---------------------|-------|------|-------|
| items/admin.py      |   5   |   0  |  100% |
| items/apps.py       |   4   |   0  |  100% |
| items/models.py     |  28   |   3  |   89% |
| items/serializers.py|  18   |   0  |  100% |
| items/tests.py      |  20   |   0  |  100% |
| items/urls.py       |   3   |   0  |  100% |
| items/views.py      |  12   |   0  |  100% |
| ---                 |  ---  | ---  |  ---  |
| **Total**           |  90   |   3  |   97% |

### 3. Searching and Saving Chat and Search History 
#### class SearchTestCase
- Query History API: Retrieves query history for a user, validates the response status code (200).
- Save Chat: Creates a user and item instance, sends a POST request to save chat records, validates the response status code (201).
- Chat History API: Retrieves chat history for a user, validates the response status code (200).
- Save Search: Creates a user instance, sends a POST request to save search records, validates the response status code (201).
- Save Search Item: Calls test_saveSearch to save a search record, creates an item instance, sends a POST request to save search item records, validates the response status code (201).

#### Coverage Information
| Name | Stmts | Miss | Cover |
| --- | --- | --- | --- |
| search/admin.py | 8 | 0 | 100% |
| search/apps.py | 4 | 0 | 100% |
| search/models.py | 42 | 1 | 98% |
| search/serializers.py | 37 | 0 | 100% |
| search/tests.py | 55 | 0 | 100% |
| search/urls.py | 3 | 0 | 100% |
| search/views.py | 86 | 13 | 85% |
| --- | --- | --- | --- |
| TOTAL | 235 | 14 | 94% |

    

### Frontend testing for React Native
 * A comprehensive testing plan for the React Native front-end will be established using **Jest**.
 * **Jest** will serve as the primary framework for unit testing, providing a robust and efficient environment for testing individual components, functions, and modules. It will ensure code reliability, facilitate test-driven development, and promote the detection of regression issues during development.  
 * Jest will enable us to maintain code quality, identify and address potential bugs, and deliver a resilient and user-friendly front-end that meets the highest standards of performance and functionality. 
 * An example of the testing code is below. 

```javascript
import React from 'react';
import {render, screen, fireEvent} from '@testing-library/react-native';
import {NavigationContainer} from '@react-navigation/native';
import SignUpScreen from '../src/screens/UnAuthenticated/SignUpScreen';

const user = {
  Email: 'test@email.com',
  Username: 'testUser',
  Password: 'testPassword',
};
jest.mock('react-native/Libraries/Alert/Alert', () => ({
  alert: jest.fn(),
}));

describe('SignUp success', () => {
  jest.useFakeTimers();
  it('snap shot', () => {
    render(
      <NavigationContainer>
        <SignUpScreen />
      </NavigationContainer>,
    );
    const json = screen.toJSON();
    expect(json).toMatchSnapshot();
  });

  it('headers correctly', () => {
    const {getByText} = render(
      <NavigationContainer>
        <SignUpScreen />
      </NavigationContainer>,
    );
    const header = getByText('Create an Account');
    expect(header).toBeDefined();
  });

  it('submits form', () => {
    const {getAllByText, getByText} = render(
      <NavigationContainer>
        <SignUpScreen />
      </NavigationContainer>,
    );
    const email = getAllByText('Email')[0];
    const username = getAllByText('Username')[0];
    const password = getAllByText('Password')[0];
    const confirm_password = getAllByText('Confirm Password')[0];
    fireEvent.changeText(email, user.Email);
    fireEvent.changeText(username, user.Username);
    fireEvent.changeText(password, user.Password);
    fireEvent.changeText(confirm_password, user.Password);

    const onSubmit = getByText('Create Account');
    expect(onSubmit).toBeDefined();
    expect(email).toBeDefined();
    expect(username).toBeDefined();
    expect(password).toBeDefined();
    expect(confirm_password).toBeDefined();
  });
});
```

#### Coverage Information
|File    | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
| --- | --- | --- | --- | --- | --- | 
| All files                   |   43.11 |    33.33 |   30.62 |   43.09 |                   |
| TryOt                      |     100 |      100 |     100 |     100 |                   |
|  App.tsx                   |     100 |      100 |     100 |     100 |                  | 
| TryOt/src/components       |   35.71 |    31.57 |   22.22 |   35.71 |    |               
|  BasicTextInput.tsx        |     100 |      100 |     100 |     100 |              |     
|  BlackBasicButton.tsx      |     100 |       50 |     100 |     100 | 18        |        
|  CatalogItem.tsx           |   33.33 |      100 |       0 |   33.33 | 13-19     |        
|  ChatBubble.tsx            |    5.26 |        0 |       0 |    5.26 | 19-64         |    
|  DismissKeyboardView.tsx   |     100 |      100 |     100 |     100 |      |             
|  HashtagChip.tsx           |   66.66 |      100 |       0 |   66.66 | 11        |        
|  ImageGridItem.tsx         |   33.33 |      100 |       0 |   33.33 | 13-19  |           
|  LoadingAndError.tsx       |      50 |       50 |     100 |      50 | 20-21,26 |         
|  QueryRefineModal.tsx      |      40 |      100 |      25 |      40 | 26-28,32-33,55    |
|  RefinedQuery.tsx          |      20 |      100 |       0 |      20 | 18-30             |
|  TextLikeButton.tsx        |     100 |      100 |     100 |     100 |                   |
| TryOt/src/constants        |     100 |       50 |     100 |     100 |                   |
|  design.ts                 |     100 |      100 |     100 |     100 |                   |
|  dev.ts                    |     100 |       50 |     100 |     100 | 1                 |
|  queryPlaceholders.ts      |     100 |      100 |     100 |     100 |        |           
| TryOt/src/navigation       |   40.42 |     8.82 |   35.71 |   39.13 |      |             
|  AppNavigator.tsx          |   81.25 |       75 |     100 |      80 | 25-29  |           
|  AuthenticatedStack.tsx    |   10.71 |        0 |       0 |   10.71 | 31-101 |           
| UnauthenticatedStack.tsx  |     100 |      100 |     100 |     100 |        |           
| ...uthenticated/HistoryTab |    62.5 |       50 |   58.33 |      60 |          |         
|  HistoryScreen.tsx         |   63.33 |       50 |   63.63 |   60.71 | 40-46,52,69-89    |
|  HistoryTab.tsx            |      50 |      100 |       0 |      50 | 19                |
| ...d/HistoryTab/components |   63.63 |      100 |   33.33 |      70 |     |              
|  HistoryCell.tsx           |      50 |      100 |       0 |      50 | 12                |
|  HistoryTabScreen.tsx      |   66.66 |      100 |      40 |      75 | 43-46 |             
| ...s/Authenticated/HomeTab |   49.36 |    26.08 |   26.92 |      50 |    |               
|  CatalogScreen.tsx         |   62.85 |       50 |   36.84 |   64.17 | ...42-144,160-197 |
|  ChatScreen.tsx            |   52.77 |       50 |   35.71 |   52.94 | ...6,75-79,87-115  |
|  HomeScreen.tsx            |      65 |       25 |   33.33 |   68.42 | 22,25-30,78-79    |
|  ItemDetailScreen.tsx      |    6.66 |        0 |       0 |    6.66 | 29-114     |       
| ...Authenticated/MyPageTab |    3.03 |        0 |       0 |    3.15 |             |      
|  ChangePasswordScreen.tsx  |       2 |        0 |       0 |    2.04 | 17-87   |          
|  MyPageScreen.tsx          |    2.12 |        0 |       0 |    2.27 | 25-141        |    
|  MyPageTab.tsx             |      50 |      100 |       0 |      50 | 17                |
| ...screens/Unauthenticated |   76.34 |    71.11 |   84.61 |   76.34 |       |            
|  LoginScreen.tsx           |   73.52 |       75 |   83.33 |   73.52 | ...34,37,46-53,68 |
|  SignUpScreen.tsx          |   77.96 |       68 |   85.71 |   77.96 | 59-78,106-107,122 |
| TryOt/src/slices           |   13.33 |      100 |      25 |   13.33 |                   |
|  user.ts                   |   13.33 |      100 |      25 |   13.33 | 25-42             |
| TryOt/src/store            |     100 |      100 |     100 |     100 |                   |
|  index.ts                  |     100 |      100 |     100 |     100 |                   |
|  reducer.ts                |     100 |      100 |     100 |     100 |                  | 
| TryOt/src/util             |   21.73 |    28.57 |      20 |   18.18 |       |            
|  tryAxios.ts               |   71.42 |      100 |     100 |   66.66 | 25-27             |


## Integration 
* All user stories should be covered.