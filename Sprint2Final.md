# **Sprint2**

## **1. Business questions**

1.1 How many are the average daily interactions for search filters across all users?
*Adaptation from Q10 in Sprint1
This is a Type 3 Business Question because it involves analyzing aggregated data to uncover patterns or trends related to user behavior. The question seeks to understand the average daily interactions for the search filter across all users, which requires data collection, statistical analysis, and possibly identifying correlations. Type 3 questions are typically exploratory, requiring more in-depth data analysis to provide actionable insights for improving user experience or optimizing feature usage. Even though the initial question considered other features, those were not implemented at the end, so it's impossible to measure their usage.

1.2 What was the most ordered box in the past month?
*Adaptation from Q4 in Sprint1
This is a type 2 question because it directly relates to the user’s purchasing behavior and interaction with the app. The information collected from this question can be used to enhance the users daily experience by showing the users' favorite box. The original question was related to users who ordered the same box more than twice, which could be interpreted as their favorite box.

1.3 Over the past month, how many seconds does it take a user to search for, select, and aggregate products to create a new order?
* Q6 from Sprint1
This is a Type 3 question because it focuses on user interaction with the app features, specifically measuring how efficiently users can complete a task (creating a new order). The insights gained from this data can directly inform changes to the user interface or experience, such as optimizing search functionality or streamlining the selection process, thereby improving daily usage for users. We just changed the word delivery for order, regarding the question in Sprint1.

1.4 TO DO

1.5 TO DO

## **2. Analytics pipeline TO DO**

## **3. Architectural design TO DO**

Rationale:

## **4. Features**

* Sensor: user's location
* Type 2 question: indicate the box that was the most ordered in the past month by all users. The data about the orders would be collected in Firebase and then, the information is retrieved to search for the most ordered box.It would be showed as a banner on top of the box.
* Context aware: when a users is within a 2km distance of a restaurant that publishes boxes in Foodies, the user would receive a push notification.
* Smart feature: text to speech that reads the available boxes and the content of the cart. This happens when the users presses on a megaphone-like button.
* Authentication: the app is connected to the authentication service of Firebase
* External services: the app retrieves information of the boxes from Firestore and sends the completed orders
* Business questions: registers events to complete business questions

## **5. Implementation of data pipeline and business questions**

Our data pipeline is based on Firebase. Firebase allows to register events and parameters related to this events through Firebase Analytics. These events are stored in Firebase in the analytics section, that will serve as the backend. Depending on the business question, we create audiences (which are groups of users related to specific events). Also, we use the Firebase Analytics front, in which we develop graphs and reports.

Business question 1.1: We generate an event each time the user uses the search bar. Specifically, when 0.8 seconds pass, and the user hasn't typed anything else. This event is sent to Firebase Analytics, along with the parameter search_term, which is basically what the user searched for. We sent this information to the analytics Dashboard, which allows us to show various important metrics: the amount of users that have used it in the past 30 days, the average amount of time a users has used it and the average amount of times a user uses it per session. We also generated a report, which shows out of all users the amount of users that used this feature. An example of this is showed bellow.

![WhatsApp Image 2024-09-22 at 8 12 29 PM](https://github.com/user-attachments/a
![WhatsApp Image 2024-09-22 at 8 12 29 PM (1)](https://github.com/user-attachments/assets/3ee5d8e1-e4fb-45ea-81c7-6f8635217354)
ssets/33f0e0df-b14f-4d86-8fd3-5b407b38824e)
![WhatsApp Image 2024-09-22 at 8 12 29 PM (2)](https://github.com/user-attachments/assets/34410d4e-d023-4099-be09-f74f0ddd9682)

Business question 1.2: In this case, we each box, or as we call it in our model, Item, has an attribute that indicates the amount of times it has been ordered. It is updated each time and order is generated. This information is updated in Firebase. When a user opens the app, all the items from Firebase are fetched and a search for the item that has been ordered the most is done. Later, a special banner is placed on top of the most ordered box, or the favorite box.

Business question 1.3: TO DO

Business question 1.4: TO DO

Business question 1.5: TO DO

## **6. Architectural and design patterns**

6.1 Architectural pattern: we implemented a MVVM architecture. 

The model 

6.2 Design pattern 1

6.3 Design pattern 2



