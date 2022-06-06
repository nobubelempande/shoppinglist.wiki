
# Introduction

‘VIII’ is a mobile application that serves as a shopping list. It caters to many requirements such as allowing a user to populate the list with items that they wish to buy and using that list as a guide when shopping to ensure that they do not forget any important items. The system saves all previous lists. It also makes it possible for the user to share the list and notifies the user about the items that are going to expire that are still in the inventory and reminds them when they need to go for shopping again. Furthermore, the system has a functionality to recommend items that have been bought when the user creates a new list.
This document elaborates the software architecture document for the system ‘VIII’. The system architecture is shown through views and styles which are explained in detail. 

# Purpose

The purpose of this document is to provide a highly detailed architecture of the software solution that we are implementing. The document includes a brief description of what the system does and how it has been accomplished. It details what type of architecture was used and the architecture style. A brief description of each view in the 4+1 view model to show how each component or layer in the software interact with each other including UML diagrams for each view.

# 4 + 1 ARCHITECTURE

> ## USE CASE VIEW:

A description of the use-case view of the software architecture. The Use Case View is important input to the selection of the set of scenarios and/or use cases that are the focus of an iteration. It describes the set of scenarios and/or use cases that represent some significant, central functionality.

Use cases:
-	Creating a shopping list
-	Adding items to a shopping list
-	Using a saved/created shopping list
-	Deleting a saved shopping list
-	Saving items from shopping lists in an inventory
-	Editing items saved in the inventory
These use cases are initiated by an actor, the user.

Architecturally Significant Use Cases:
UC 1: Creating a shopping list
-	This use case describes how the user creates a shopping list using the application. A unique name is given by the user to save and identify the shopping list. The actor starting this use case is the user.
UC 2: Adding items to a shopping list
-	This use case allows the user to add items to his/her shopping list, in order to use said shopping list. The actor starting this use case is the user.
UC 3: Using a saved/created shopping list
-	This use case allows the user to use an already created (and saved) shopping list. The user will be able to tick off items from the shopping list in use. The actor starting this use case is the user.
UC 4: Deleting a saved shopping list
-	This use case describes how the user can remove a saved shopping list. The actor starting this use case is the user.
UC 5: Saving items from shopping lists in an inventory
-	This use case describes how the user can save items ticked off from shopping lists into an inventory. After using a shopping list, if the user chooses to, items that have been ticked off are then added and saved in the inventory. The actor starting this use case is the user.
UC 6: Editing items saved in the inventory
-	This use case allows the user to edit details about the items saved in the inventory. These details include the item’s price, it’s quantity in the inventory and the item’s expiration date. The user is the actor for this use case.


**Use Case Diagram:**

![USE CASE DIAGRAM drawio](https://user-images.githubusercontent.com/79459271/169687647-44e4e6e1-0e04-4584-abb0-9fff653e953e.png)

> Statistics use case
![GRAPH drawio](https://user-images.githubusercontent.com/79459271/172150519-ff4905c3-b6ae-43f0-9565-03da0deebc02.png)

> Exporting use case
![PDF drawio](https://user-images.githubusercontent.com/79459271/172150658-5fbdeb21-88da-4b5f-b574-f433aef4f656.png)

> Items by category use case
![recomend drawio](https://user-images.githubusercontent.com/79459271/172150840-9c311a0f-8705-498f-906f-d061023dab16.png)

> Change theme use case
![THEME](https://user-images.githubusercontent.com/79459271/172151023-afbe7c8e-f130-4961-bb26-4b6d65e066fb.png)


> Reminders use case
![remind drawio](https://user-images.githubusercontent.com/79459271/172151114-25be4deb-c37b-4079-b4a2-69f3fbe800f7.png)










> ## Logical View:

A description of the logical view of the architecture. Describes the most important classes, their organization in service packages and subsystems, and the organization of these subsystems into layers. Also describes the most important use-case realizations, for example, the dynamic aspects of the architecture. Class diagrams may be included to illustrate the relationships between architecturally significant classes, subsystems, packages and layers. 

Classes:	
-	ShoppingList Class		
Interacts with the Item class when items are added to each shopping list. It also allows saving of the different shopping lists in the DB. Unique names are used to uniquely identify the shopping lists.

-	Item Class			
This class interacts with both the Shopping list and Inventory classes. When items are added to each shopping list, a record of the item is kept to keep track of the different details of the item (quantity, price and expiration date).


-	Inventory Class		
Once an item is ticked off a shopping list in use, that item (along with its details) is added to the inventory and hence this class keeps track of said items 


-	When interacting with the app to, for example, view and access a saved shopping list or simply saving one; the user class interacts with the saved shopping lists which then gets the necessary data to show details about the saved lists via the separate shopping list class. 
[via class diagrams]


**State Diagram:**

![state diagram for the whole system](https://user-images.githubusercontent.com/79459271/169687659-81803bda-1f4f-4123-b0e3-8afb1bfd5a5a.png)



**Class Diagram:**


![Class diagram (1)](https://user-images.githubusercontent.com/79459271/169687668-ce120a91-06c4-4e54-9cdb-5a356ccbb514.png)


> ## Process View:

A description of the process view of the architecture. Describes the tasks (processes and threads) involved in the system's execution, their interactions and configurations. Also describes the allocation of objects and classes to tasks.

<process> CreateShoppingList 
This process can occur multiple times for one user. Only one instance of the process per occurrence.

<process> UseShoppingList
One instance of the process when the user uses a shopping list. The user can only use one shopping list at a time.

<process> AddToInventory
There can only be one instance of this process. But this process can occur multiple times when multiple items are added from different shopping lists. Only one set of a singular item or multiple items can be added to the inventory at a time.

-	As the user interacts with the app by pressing buttons, inputting data, etc on the application’s View; the application then sends requests to the database server to get and insert data relevant to each action/functionality (like saving a shopping list created and named by the user). The database server then sends back the appropriate responses to these requests, and thus the user interface/view is then updated accordingly.



* activityAddShoppingList

![activityAddShoppingList drawio](https://user-images.githubusercontent.com/79459271/169660153-95e1dc16-3ef7-47e6-b7a3-a12b7defce59.png)




* activityAddItemsToShoppingList


![activityAddItemsToShoppingList drawio](https://user-images.githubusercontent.com/79459271/169660178-19789a22-2f08-4ab2-8aac-a789863af2ef.png)



* UseList

![UseList drawio(1)](https://user-images.githubusercontent.com/79459271/169659776-a44cba4b-19a3-4242-a5d5-25764ff55d7a.png)


* ViewItemInventory

![ViewItemInventory drawio drawio](https://user-images.githubusercontent.com/79459271/169659783-5489db76-4e3c-442b-9efb-65fc3a2919dd.png)


* ViewStatistics

![ViewStatistics drawio drawio](https://user-images.githubusercontent.com/79459271/169794959-83262c8f-ca11-424a-a581-b2cc335b6155.png)





**Activity Diagram:**

![Add and Update Items](https://user-images.githubusercontent.com/79459271/169687695-487bf268-ac5f-4255-b5fa-dd500e073aa7.png)


![Create List Name](https://user-images.githubusercontent.com/79459271/169687721-cdd081a8-818a-485a-8159-553a8997963d.png)


* View Inventory and statistics

![View Inventory and statistic](https://user-images.githubusercontent.com/79459271/169687747-cc4954ba-4d7e-40cd-a742-346dbddab97c.png)



> ## Implementation/Physical View:

-	The software application is to be deployed on an android phone (supporting version [?] or later) and the server is a local database embedded within the application because the application will generally be used offline. 

-	The user interacts with the offline mobile application via its user interface (software application views coded in Java and XML files) by pressing buttons and inputting data via typing. The User Interface Controller then processes this input with the help of the model to show the different application views on screen for the user to complete whatever desired task.  


**Deployment Diagram:**

![Deployement Diagram drawio](https://user-images.githubusercontent.com/79459271/169659804-decbae70-f1e5-46c6-9b2c-f4069d5bf8c3.png)




> ## Development view:

A description of the development view of the architecture Describes the various physical nodes for the most typical platform configurations. Also describes the allocation of tasks (from the Process View) to the physical nodes.

-	When the user wants to use or access a shopping list on the mobile applications, data captured from the user’s input is passed to a controller component which then interacts with the database to retrieve this needed information. Information such as the specified list and/or its items. This is shown to the end user / client by having a user interface component which then accordingly updates the application view.


**Component Diagram:**

![Component Diagram drawio](https://user-images.githubusercontent.com/79459271/169659808-c3dfb1ea-1b90-4eeb-8fb0-c41de8513710.png)



# ARCHITECTURAL OVERVIEW

# Model View Controller (MVC) Architecture Type:
-	With the Model-View-Controller architecture type, even though the code can tend to get complex at times; it still allows for easy modification, high cohesion, low coupling, and most importantly simultaneous software development amongst a team of developers. The Model is concerned with data related logic, the View is what the end user sees (UI) and the Controller is responsible for processing requests (getting data from the Model and passing it to the View). 
-	User interacts with the mobile app with the intention of creating and saving a shopping list, for example. From the on-screen views and pages, the application’s View; the Controller then takes this input from the user (user pressing a button, entering data via text, etc) and processes it to give the application its various functionalities. 
-	This is done by obtaining the appropriate data from the Model, which accesses the database via [SQLite/Firebase] to update and/or extract the relevant data. Using this data from the Model, the Controller will then invoke the appropriate user interface update to be done by the application’s View (via XML and Java files)

# Client-Server
> ## Client
Users will be able to access the Shopping List offline.  Users can only deploy the app in an android device.

> ## Server
The system will be hosted on the local server in android studio. SQLite will be used as the central database server.

## Architecture Diagram
![high level architecture](https://user-images.githubusercontent.com/79459271/162618755-f524a8e5-049e-4ca6-9d97-d13251154f8d.jpg)

 

## Architectural description

> ### Shopping list app
* 	The user creates a new shopping list by clicking a button in the homepage.
* 	The app gives feedback to the user in the form of a new interface.
* 	The user then enters the name of the list and can populate the list with items they wish to buy.
* 	The user can save the list.
* 	The system inserts the list name and the items to the database.
* 	The database server sends a response that the data has been inserted successfully.
* 	The system then sends feedback to the user by moving to the homepage.
* 	The user clicks the saved list to view the items there and tick the item that they have bought. The user can also view their monthly spending.  
* 	The system sends the request to the database.
* 	The database sends the response which would be the list containing the items. And the total spending.
* 	User edits the list to add price of an item, add an expiry date if it exists
* 	System updates the database and inserts more data in the tables.
* 	The server sends a response that the data has been added successfully.
* 	The system sends feedback by opening a new interface called the inventory list that adds the items that have been bought.

# Development tools
The project incorporates many development tools.
* Programming: Android Studio
* Database: Initially it will be on Android Studio, a local database.
* Diagrams: Draw.io
* Database connector: SQLite, and later we will use lamp server and PHP for the MYSQL connector.
* Schedule: Jira

***

> Authors: 
Nobubele Mpande, Delisa Dlamini, Phezile Bhengu, Anderson Moyo
