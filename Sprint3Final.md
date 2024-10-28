# **Sprint 3**

## **1. Everything from Sprint2 is finished**


## **2. Connectivity strategies**

### 2.1 Strategies

### 2.2 Explanation

### 2.3 Scenarios


1. Title/ID: Displaying boxes under no connection

o Event description: In the home view, the available boxes are showed. The information related to this boxes is fetched from Firebase. 

o System response: Taking into consideration that boxes are updated every 30 seconds (because the inventory changes all the time), if there is no internet, the user would not be able to view the boxes. Instead, a spinner and a message informing the user that the boxes can't be displayed because there is no internet connection.

o Possible antipatterns: Non informative messages -> It could happen, but we displayed a message that specifies why the user isn't able to view the boxes

o Caching and retrieving strategy: There is no cache strategy as the content of the available boxes is changing all the time. That's why we considered wrong that the user views a las version, as a selected item might not be available when the connection is recovered.

o Storage type: not used for the previous explained reason

o Stored data type: not used for the previous explained reason


2. Title/ID: An order shouldn't be allowed to be created or cancelled under no connection

o Event description: A user shouldn't be allowed to create or cancel an order, as this information has to be received by the system and communicated to the restaurant in real time.

o System response: The system doesn't allow to create or cancel an order, as a result, an alert as a notification, would be displayed to the user. The users won't be able to perform the action until the connection is recovered.

o Possible anti patterns: Blocked app -> the app could block if the user presses the button to create or cancel multiple times. We managed this by displaying the alert really fast, avoiding this problem.

o Caching and retrieving strategy: 

o Storage type

o Stored data type


No connection, the user shouldn't be allowed to log in or register

No connection, the user should be informed why he/she can't log in

No connection, the location stored in the caché is loaded



### 2.4 How app behaves in them

Swift

Kotlin


## **3. Business questions**

Business questions from Sprint 2: 
Type2: 2
Type3: 2
Type4: 1

Business questions from Sprint 3:
Type2: 2
Type3: 1
Type4: 3

Total business questions:
Type2: 4
Type3: 3
Type4: 4

### 3.1 Average spend of a user Type4  Juan

### 3.2 Most ordered restaurant Type4 Vale

### 3.3 Hours in which there are more orders Type4

### 3.4 Button to filter favorite box Type2   Daniela

### 3.5 Button to filter cheaper Type2   Andy A

### 3.6 Usage of button to order favorite box Type3  Mari


## **4. Multithreading**

4.1 For fetching items: nested threads

SS from Swift

SS from Kotlin

4.2 For CAS features

SS from Swift

SS from Kotlin

4.3 For checking location

SS from Swift

SS from Kotlin


## **5. Local storage**

Swift

5.1 Local DB

5.2 Firebase

5.3 Preferences

Kotlin

5.1 Local DB

5.2 Preferences home icon

5.3 Preferences user info


## **6. Connectivity for features**

Strategies

Explanation

Scenarios
Location is turned off, the user can't use the app

How app behaves in them


## **7. Caching strategy**

Swift

7.1 Cart

7.2 Home check 

7.3 Favorites

7.4 Images

Kotlin

7.1 Firebase

7.2 Cart

7.3 Home check

7.4 Images


## **8. Explanations in Viva Voce**


## **9. List functionalities**

9.a Functionalities:

Sprint2:
Sensor: user's location
Type 2 question: indicate the box that was the most ordered in the past month by all users. The data about the orders would be collected in Firebase and then, the information is retrieved to search for the most ordered box.It would be showed as a banner on top of the box.
Context aware: when a users is within a 2km distance of a restaurant that publishes boxes in Foodies, the user would receive a push notification.
Smart feature: text to speech that reads the available boxes and the content of the cart. This happens when the users presses on a megaphone-like button.
Authentication: the app is connected to the authentication service of Firebase
External services: the app retrieves information of the boxes from Firestore and sends the completed orders
Business questions: registers events to complete business questions

Sprint3:

9.b BQs: referred in the Wiki in literal 3

9.c Connectivity: referred in the Wiki in literal 2 and 6

9.d Local storage: referred in the Wiki in literal 5

9.f Caching strategies


## **10. Real devices**

SS Swift

SS Kotlin


## **11. Bugs**

Ordenar el carrito cuando esté vacío
Cancelar cuando se pide la ubicación
Registro de un correo que ya existe
Ingresar cantidad excesiva de caracteres en un campo
Agregar cosas al carrito después de haber hecho una orden

## **12. Ethics component**

## **13. Collaboration**

Gitflow

Issues

## **14. Individual**

Milestones

Boards



