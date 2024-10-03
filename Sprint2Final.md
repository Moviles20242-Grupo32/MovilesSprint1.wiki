# **Sprint2**

Pre: Repos explanation-> We are not storing locally anything, therefore, we don't have a repository for the back. All the information about events functions through Firebase Analytics. Also, we manage the backend of the analytics engine and the front through FirebaseAnalytics, so we don't have a repo for the analytics part either. We explained this situation to our professor Mario, and he told us it was okay to have only one.

Links:

Repo Swift: https://github.com/Moviles20242-Grupo32/SwiftSprint2

Repo Kotlin: https://github.com/Moviles20242-Grupo32/KotlinSprint2

Project Swift: https://github.com/orgs/Moviles20242-Grupo32/projects/3

Project Kotlin: https://github.com/orgs/Moviles20242-Grupo32/projects/4

## **1. Business questions**

*Mario told us the business question type 2 could be repeated among apps. In this case, we did another type 2 question but, the one that's shared is the 1.2 question bellow.

1.1 How many are the average daily interactions for search filters across all users?
*Adaptation from Q10 in Sprint1
This is a Type 3 Business Question because it involves analyzing aggregated data to uncover patterns or trends related to user behavior. The question seeks to understand the average daily interactions for the search filter across all users, which requires data collection, statistical analysis, and possibly identifying correlations. Type 3 questions are typically exploratory, requiring more in-depth data analysis to provide actionable insights for improving user experience or optimizing feature usage. Even though the initial question considered other features, those were not implemented at the end, so it's impossible to measure their usage.

1.2 What was the most ordered box in the past month?
*Adaptation from Q4 in Sprint1
This is a type 2 question because it directly relates to the user’s purchasing behavior and interaction with the app. The information collected from this question can be used to enhance the users daily experience by showing the users' favorite box. The original question was related to users who ordered the same box more than twice, which could be interpreted as their favorite box.

1.3 Over the past month, how many seconds does it take a user to search for, select, and aggregate products to create a new order?
*Q6 from Sprint1
This is a Type 3 question because it focuses on user interaction with the app features, specifically measuring how efficiently users can complete a task (creating a new order). The insights gained from this data can directly inform changes to the user interface or experience, such as optimizing search functionality or streamlining the selection process, thereby improving daily usage for users. We just changed the word delivery for order, regarding the question in Sprint1.

1.4 What is the total number of users that have ordered in the last month?
*Adaptation from Q13 in Sprint1
This is a type 4 question because it focuses on information that can be used by the company or third-party companies to take advantage of. In this case, knowing the total number of users it is possible to know the potential customers of restaurants or other companies such as touristic agencies and it can be used to benefit the app or sell this information to third-parties such as restaurants or hotels to gain valuable insights of possible customers.

1.5 What were the top most ordered boxes during the past month by a user?
This is a type 2 question because reordering mystery boxes based on the user's purchase history directly enhances the user experience by providing a personalized view of the most relevant options. Users are more likely to select products they have previously enjoyed, which increases engagement and satisfaction. This dynamic ordering saves the user time by displaying their preferred items first, reducing the effort to search for them manually. As a result, the interaction becomes more intuitive, leading to a more efficient and enjoyable shopping experience.

## **2. Analytics pipeline**

![Analyticspipeline drawio](https://github.com/user-attachments/assets/641d2e5b-2422-4460-b8c6-c364faa25525)

The data pipeline for the app begins with the Data Source Layer, where user interactions generate data as they use the app (making an order, using a feature, etc.). This data is captured and transmitted through the Integration Layer, where Firebase SDKs and REST APIs handle the communication between the app and Firebase. Once the data is collected, it’s stored in the Storage Layer, specifically in Firestore Database (that is the data base that has all the users, items, and orders data) and the Firebase Analytics storage (where all the data from the logs and behavior from the app is kept. 
Then the data from the user’s behavior is processed by the analytics engine and the data from the data base is processed locally on the app using In-app Logic all this in the Processing Layer. Finally, the processed data is displayed on the Analytics dashboard to the developers or in the app to the user all this in the Presentation Layer.


## **3. Architectural design**

*Mario told us that we could repeat patterns in each app, so both 3 patterns are implemented in both apps.

### Class diagram

> #### Phone
> ![Phone drawio](https://github.com/user-attachments/assets/6675dd57-e9a2-447b-8c1e-4e274005a209)

> #### Back
> ![Back drawio](https://github.com/user-attachments/assets/fcf58334-853f-44f5-af15-fd6ba003ac8e)

### Components diagram

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 10 40 34 a  m" src="https://github.com/user-attachments/assets/6186b18c-1fe0-40de-b7a8-2670391420b1">

In this diagram, it can be observed the different layers that compose the MVVM architecture pattern. Also, the connection of the app to Firebase through a service adapter, managed as a singleton. These patterns would be explained in depth ahead.


### Deployment diagram 

![Deployment Diagram](https://github.com/user-attachments/assets/9d3aeba5-3244-41fd-8d32-14b06a227a57)

In this diagram, it can be observed how the apps connect to Firebase.

3.1 Architectural pattern: we implemented a MVVM architecture. 

The image shows the distribution of the files in the 3 parts. The Registration and Login views communicate with AuthViewModel, which communicates with the User in model. The Home, Profile and Cart views communicate with HomeViewModel, which communicates with Cart and Item in the Model.

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 33 57 p  m" src="https://github.com/user-attachments/assets/f5f0064b-4aca-4ed0-bf44-fe2b57b3e399">

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 33 57 p  m" src="https://github.com/user-attachments/assets/1480e529-89d7-496c-ac2d-ca6532b1c177">

Rationale: this architecture allow us to assign each component a clear responsibility and make the codebase easier to understand and maintain. Regarding Swift, SwiftUI supports reactive programming, MVVM allows for automatic UI updates when data changes. Also, SwiftUI uses bindings and @Published properties to automatically update views, creating a smoother user experience. SwiftUI naturally aligns with MVVM due to its reactive nature. MVVM allows for simpler and more intuitive SwiftUI code, leveraging property wrappers like @State, @ObservedObject, and @Published for efficient state management.

Rationale: Adopting the MVVM architecture in Kotlin provides a clear separation of concerns, which simplifies testing and maintenance. In the context of Jetpack Compose, MVVM naturally complements Compose's declarative UI by allowing the ViewModel to handle state and business logic, while the UI remains reactive to state changes. Jetpack Compose’s state management system, using State, MutableState, and LiveData or StateFlow in ViewModels, enables seamless automatic UI updates when the underlying data changes. This architecture helps maintain a cleaner, more modular codebase, making it easier to scale and refactor over time. MVVM also enhances testability by decoupling the UI from the business logic, allowing the ViewModel to be unit tested without involving the UI layer.


3.2 Design pattern 1 Service Adapter: we implemented a service adapter that is in charge of managing any access to the data base. It is called by AuthViewModel regarding authentication and user informations and it is called by HomeViewModel to manage anything related to the boxes and the orders. It is built in a class called DatabaseManager.

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 45 33 p  m" src="https://github.com/user-attachments/assets/b49c911c-12bf-477b-81f4-e51b000ad0ea">

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 45 48 p  m" src="https://github.com/user-attachments/assets/a86c62f6-cadb-4702-9ed5-5a3a30a57199">

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 45 48 p  m" src="https://github.com/user-attachments/assets/da5e300c-31c0-4332-85b0-92c970ad7764">

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 45 48 p  m" src="https://github.com/user-attachments/assets/d4e94df6-b62c-4cbe-a009-350554e1a63a">


Rationale: this patter allows us to decouple the manipulation of the data base from actions in the View and ViewModel. Also, all the logic related to Firestore is managed in the same place. Additionally, if we needed to change the data base it would be easier. 


3.3 Design pattern 2 Singleton: to avoid confusions by having 2 instances that manage the data base we implemented the singleton pattern in the service adapter.

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 46 09 p  m" src="https://github.com/user-attachments/assets/9c31658e-73e6-4710-b8d6-42baa0f8c76f">

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 46 09 p  m" src="https://github.com/user-attachments/assets/d2a6999a-9d06-4142-9022-29864dda8494">


Rationale: this pattern ensures that there is only one instance of the database manager that can be accessed globally throughout the application. This simplifies access to the database without needing to pass instances between different components or views.

## **4. Features**

* Sensor: user's location
* Type 2 question: indicate the box that was the most ordered in the past month by all users. The data about the orders would be collected in Firebase and then, the information is retrieved to search for the most ordered box.It would be showed as a banner on top of the box.
* Context aware: when a users is within a 2km distance of a restaurant that publishes boxes in Foodies, the user would receive a push notification.
* Smart feature: text to speech that reads the available boxes and the content of the cart. This happens when the users presses on a megaphone-like button.
* Authentication: the app is connected to the authentication service of Firebase
* External services: the app retrieves information of the boxes from Firestore and sends the completed orders
* Business questions: registers events to complete business questions

Additional: add boxes to cart, search boxes by name, increase or decrease amount of a box in the cart, delete a box from the cart, check out or cancel an order.

## **5. Implementation of data pipeline and business questions**

Our data pipeline is based on Firebase. Firebase allows to register events and parameters related to this events through Firebase Analytics. These events are stored in Firebase in the analytics section, that will serve as the backend. Depending on the business question, we create audiences (which are groups of users related to specific events). Also, we use the Firebase Analytics front, in which we develop graphs and reports.

Business question 1.1: We generate an event each time the user uses the search bar. Specifically, when 0.8 seconds pass, and the user hasn't typed anything else. This event is sent to Firebase Analytics, along with the parameter search_term, which is basically what the user searched for. We sent this information to the analytics Dashboard, which allows us to show various important metrics: the amount of users that have used it in the past 30 days, the average amount of time a users has used it and the average amount of times a user uses it per session. We also generated a report, which shows out of all users the amount of users that used this feature. An example of this is shown below.

<img width="400" alt="WhatsApp Image 2024-09-22 at 8 12 29 PM" src="https://github.com/user-attachments/assets/dd503549-ff53-48b7-b794-1089559b71ca">

<img width="400" alt="WhatsApp Image 2024-09-22 at 8 12 29 PM (1)" src="https://github.com/user-attachments/assets/9d9b96f1-b296-4d57-a68d-aac14b84743b">

<img width="400" alt="WhatsApp Image 2024-09-22 at 8 12 29 PM (2)" src="https://github.com/user-attachments/assets/b28fc5a8-111f-4e74-87f0-39db05c7ed4b">


Business question 1.2: In this case, we each box, or as we call it in our model, Item, has an attribute that indicates the amount of times it has been ordered. It is updated each time and order is generated. This information is updated in Firebase. When a user opens the app, all the items from Firebase are fetched and a search for the item that has been ordered the most is done. Later, an orange star is placed on top of the most ordered box, or the favorite box.

Swift:

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 10 53 13 a  m" src="https://github.com/user-attachments/assets/54695a90-5e52-4928-8146-8674b03186d3">


Kotlin:

Business question 1.3: We generate an event each time the user adds a product to the cart and each time the user clicks on the button to proceed to checkout. We use the information captured in this events to calculate the average time the user takes to select his/her products and proceed to checkout. This information is sent to Firebase Analytics as a single variable with the elapsed time (in seconds) since the user first clicked a product to add it to the cart until the user is ready to create his/her order and clicks on the proceed to checkout button. We send this information to the analytics Dashboard, which allows us to show a relevant metric: the ratio of the amount of users that take more than 10 seconds to create an order as compared to the rest of the users.

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 9 38 20 a  m" src="https://github.com/user-attachments/assets/ef744b6f-fe70-4733-87be-5e67c4c67c70">

Business question 1.4: We generate an event called purchased each time a user click the checkout button to register the action and the price the user spent. This information is uploaded to Firebase Analytics as an integer value.This allows to track how much is the average amount spent by an user so it can be used later to the advantage of the app or sold to third-party companies.
 
<img width="400" alt="IMG_1185" src="https://github.com/user-attachments/assets/2bd36263-4282-4ceb-9e6e-330a2e753199">

<img width="400" alt="IMG_1184" src="https://github.com/user-attachments/assets/e2f47ba2-a95e-4f76-9f45-6c2a7576ac76">

<img width="400" alt="IMG_1183" src="https://github.com/user-attachments/assets/463deba4-6728-4f41-9f5e-4cf5d6c91058">



Business question 1.5: We generate an event each time a user places an order for a mystery box. The event is triggered when a user selects items and completes the order by clicking the checkout button. This event captures parameters such as item_name, item_cost, and item_quantity. Additionally, each item has a times_ordered attribute that is updated with the number of times the user has ordered that particular box. By using this information, we dynamically reorder the mystery boxes based on user preferences to enhance personalization and improve the user experience.

<img width="432" alt="Captura de pantalla 2024-10-01 a las 10 31 54 p  m" src="https://github.com/user-attachments/assets/6b7ac6be-a49f-4f1f-895c-38377633c4aa">



## **6. Architectural and design patterns**
Explanation in literal 3

## **7. Views**

**Swift:**

* 1. Login, Register, Profile
<img width="400" alt="Simulator Screenshot - iPhone 16 Pro - 2024-10-01 at 10 18 58" src="https://github.com/user-attachments/assets/ee3a684c-9dd5-437e-ac66-b16a242afa4b">

<img width="400" alt="Simulator Screenshot - iPhone 16 Pro - 2024-10-01 at 10 31 45" src="https://github.com/user-attachments/assets/751b5c66-d586-4269-9453-1cd75835654c">

<img width="400" alt="Simulator Screenshot - iPhone 16 Pro - 2024-10-01 at 10 31 49" src="https://github.com/user-attachments/assets/65b1bf3c-f162-4981-9379-fe83b99e9e9d">

* 2. Home

<img width="400" alt="Simulator Screenshot - iPhone 16 Pro - 2024-10-01 at 10 19 09" src="https://github.com/user-attachments/assets/4d1af385-9a64-423e-94fb-a9803ba28ea9">


* 3. Cart

<img width="400" alt="Simulator Screenshot - iPhone 16 Pro - 2024-10-01 at 10 19 20" src="https://github.com/user-attachments/assets/34e52f3f-d92a-4e8a-bdce-5bb74594ce83">



**Kotlin:**

* 1. Login, Register, Profile

<img width="400" alt="login" src="https://github.com/user-attachments/assets/eda77f8d-8e75-438b-a231-fac07a0fefcd">
<img width="400" alt="login" src="https://github.com/user-attachments/assets/5c01ffb3-7c38-4f8a-802b-a420c88f5543">


* 2. Home

<img width="400" alt="home" src="https://github.com/user-attachments/assets/22daabd4-62a9-4526-8f6d-f1025af828db">

* 3. Cart
<img width="276" alt="Captura de pantalla 2024-10-01 a las 10 04 19 p  m" src="https://github.com/user-attachments/assets/7ed4adfd-c0be-44bc-9c8a-a8126c1f07ec">
<img width="276" alt="Captura de pantalla 2024-10-01 a las 10 04 54 p  m" src="https://github.com/user-attachments/assets/20b39ef6-256c-47dd-94ca-7add25bb81b6">
<img width="278" alt="Captura de pantalla 2024-10-01 a las 10 05 06 p  m" src="https://github.com/user-attachments/assets/4a8622aa-9fbd-43f1-8e35-5c5a488200b7">




## **8. Functionalities**

### a) Sensor

Swift

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 10 31 21 a  m" src="https://github.com/user-attachments/assets/3eaa0560-bf86-4942-a2b5-6bed1920b8ae">

Kotlin

<img width="400" alt="Sensor"  src = "https://github.com/user-attachments/assets/8ca47388-ead2-492f-ad43-d64b00ad7d18">


### b) Type2

Swift

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 10 23 16 a  m" src="https://github.com/user-attachments/assets/21a8e9cf-f4af-4815-8ddc-149da1858275">

Kotlin

<img width="400" alt="type 2"  src = "https://github.com/user-attachments/assets/f9db3504-9908-4ba5-8030-b482f61cf02f">

### c) Context aware

Swift

<img width="400" alt="Simulator Screenshot - iPhone 16 Pro - 2024-10-01 at 10 30 26" src="https://github.com/user-attachments/assets/a7ba8c42-009f-4b55-b1f9-f0c75036d7e5">

Kotlin

<img width="400" alt="CAS" src="https://github.com/user-attachments/assets/cdb2b567-c4b2-41b7-8730-3c0ab640b368">


### d) Smart Features

Swift

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 10 37 24 a  m" src="https://github.com/user-attachments/assets/9b3405f2-d6c1-4584-b124-05ae80c5f2e4">

Kotlin

<img width="400" alt="Smart" src = "https://github.com/user-attachments/assets/9f0dcb41-2468-46a8-b803-559fb0e99d90">


### e) Authentication

Swift

Login:

<img width="430" alt="Captura de pantalla 2024-10-02 a la(s) 9 48 23 p  m" src="https://github.com/user-attachments/assets/1dcffff1-66df-4c2a-b50a-37bd8bdabea4">
<img width="428" alt="Captura de pantalla 2024-10-02 a la(s) 9 50 52 p  m" src="https://github.com/user-attachments/assets/55c18b5e-fac9-4ee9-807e-2449318d008a">
<img width="432" alt="Captura de pantalla 2024-10-02 a la(s) 9 49 09 p  m" src="https://github.com/user-attachments/assets/354e9978-9a92-405e-8ae2-49a361e2e40e">

Registration:

<img width="427" alt="Captura de pantalla 2024-10-02 a la(s) 9 56 17 p  m" src="https://github.com/user-attachments/assets/d65a84d6-0800-4f45-9f5a-ef13d6db547d">
<img width="429" alt="Captura de pantalla 2024-10-02 a la(s) 9 56 36 p  m" src="https://github.com/user-attachments/assets/d01dde04-eb47-4442-8fed-6eca4c33cdca">
<img width="435" alt="Captura de pantalla 2024-10-02 a la(s) 9 57 30 p  m" src="https://github.com/user-attachments/assets/ce188518-ad34-4f40-9508-c2a57c553fb6">


Kotlin

<img width="400" alt="login" src="https://github.com/user-attachments/assets/ba1fa54b-f6b5-45ba-b891-0f4b2340423c">
<img width="400" alt="login" src="https://github.com/user-attachments/assets/e0bb39c3-22c0-49ae-bbe9-59d554882b5b">



### f) External

<img width="400" alt="Captura de pantalla 2024-10-01 a la(s) 10 37 59 a  m" src="https://github.com/user-attachments/assets/6e7524f6-f5f3-48f2-8d8f-add689b1e142">


## **9. Collaboration**

*You can find more in the different projects, which links are at the top part of this Wiki. Also, you can direct to the milestones in the different repositories.

Stablished rule sets

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 50 34 p  m" src="https://github.com/user-attachments/assets/25912379-03c6-46da-8b7c-2ed28b2a0d8c">

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 51 02 p  m" src="https://github.com/user-attachments/assets/a1b31254-eacc-42ea-8540-cfad88219bf8">


## **10. Individual**

* Swift
Milestones

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 55 42 p  m" src="https://github.com/user-attachments/assets/f7be541b-c5cf-4054-af4c-90efffa2d82b">

https://github.com/Moviles20242-Grupo32/SwiftSprint2/milestones

Board

<img width="400" alt="Captura de pantalla 2024-09-24 a la(s) 2 53 22 p  m" src="https://github.com/user-attachments/assets/cce86429-e1af-4931-a52a-4a541902ffad">

https://github.com/orgs/Moviles20242-Grupo32/projects/3

* Kotlin

Milestones

<img width="400" alt="image" src="https://github.com/user-attachments/assets/1655eafc-a9bf-42c5-9a87-cbe5f29435a2">

https://github.com/Moviles20242-Grupo32/KotlinSprint2/milestones

Board

<img width="400" alt="image" src="https://github.com/user-attachments/assets/76b87287-ab54-45fa-a3dd-2b019d00b3c6">

https://github.com/orgs/Moviles20242-Grupo32/projects/4

## **11. Ethical component**

https://www.youtube.com/watch?v=WTW_z0KQzIY

