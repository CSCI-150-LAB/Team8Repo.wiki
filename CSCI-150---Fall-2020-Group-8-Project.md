# MyCar

## Introduction

### **Purpose**

MyCar is an Android OS mobile based software application that allows a customer to securely log in and rent a vehicle directly from a dealership based on their personal preferences for the purpose of entertainment and/or transportation.

### **Scope**

The software is for usage with consumers who either don't own a vehicle and need transportation, or for consumers who already own a vehicle but want to drive something different for the purpose of testing (in the event of new car shopping), pleasure, or business. The primary reason for the app versus existing car rental apps is that the user gets to choose what they want instead of having a limited selection or no selection to pick from.
Three different user types can access the software:

* Client (consumer)
* Dealership
* App Admin

## Description

**Application Components**

![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/150_project_components_01.jpg)

### **Client**

The client interfaces with the server, which in turn hosts the database holding the data that the client interacts with. Personal details such as name, email, address, and password are stored using encrypted techniques. The client also searches for vehicles using a local database, and features are able to be filtered and isolated to finalize a choice for an order.

### **Dealership**

The Dealership has its own type of login separate from the client, personal details of the business can be stored using encrypted methods. Individual vehicles from the dealership's inventory to be rented by the client are stored in a local database.

### **App Admin**

The administrator has its own type of login separate from the client or the dealership types, and is strictly for maintaining the list of users (both client and dealership) with the capability of account deletion.

### **Server**

The server is driven by Google, and all authentication read/write traffic utilizes it through the means of their Firebase platform.

### **Remote Database**

This project uses Google's Firebase database, which is a platform designed for mobile applications such as MyCar using an Android OS and is classified as a BaaS (Backend-as-a-Service).

### **Local Database**

MyCar utilizes a local database for reading and writing data for the vehicle information. The local database stores data in the form of strings and integers, and is accessed by both the client and dealership login types.

## Requirements

### **Client UI Requirements Overview**

* Login
* Registration
* Dashboard
* Settings
* Search
* Select
* Shopping Cart
* Orders
* Calendar

### **Dealership UI Requirements Overview**

* Login
* Registration
* Dashboard
* Settings
* Inventory

### **Administrator UI Requirements Overview**

* Login
* User Accounts

### **Shared UI Elements**
***
**Login Screen** --- _ID_: Login
> * Function: Allows the user to login to the app. 
> * Dependencies: None

**Registration Screen** --- _ID_: Register
>> * Function: Allows the user to register an account to use the app. 
>> * Dependencies: Login

### **Client UI Elements**
***
**Client Dashboard** --- _ID_: C-Dashboard
> * Function: A landing page after login. Hosts a number of features the client can use to do various tasks. 
> * Dependencies: Login

**Search Vehicles** --- _ID_: Search
>> * Function: Searches for a vehicle based on a number of filters customized by the user. 
>> * Dependencies: C-Dashboard

**Select Vehicle** --- _ID_: Select
>>> * Function: Allows the user to select a from a list of vehicles based on their search criteria on the Search page. 
>>> * Dependencies: Search

**Shopping Cart** --- _ID_: Cart
>>>> * Function: Displays the vehicle currently selected by the user prior to submitting the reservation. 
>>>> * Dependencies: C-Dashboard, Select

**Order Confirmation** --- _ID_: Confirm
>>>>> * Function: Provides a confirmation of the reservation in the Shopping Cart. 
>>>>> * Dependencies: Cart

**Current Reservations** --- _ID_: Reservations
>> * Function: Displays the user's current orders with name of the vehicle, features, and how long the reservation will last. 
>> * Dependencies: C-Dashboard

**Calendar View** --- _ID_: Calendar
>>> * Function: Shows a calendar page that highlights which dates the user has a reservation for. 
>>> * Dependencies: Reservations

**Update Account Info** --- _ID_: C-Update
>> * Function: Allows the user modify their account details (name, email, password, etc.) 
>> * Dependencies: C-Dashboard

**Client Logout** --- _ID_: C-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: C-Dashboard

### **Dealership UI Elements**
***
**Dealership Dashboard** --- _ID_: D-Dashboard 
> * Function: A landing page after login. Hosts a number of features the user can use to do various tasks. 
> * Dependencies: Login

**View Inventory** --- _ID_: Inventory
>> * Function: A page that displays the entire inventory available to be reserved by the client. The user can add or delete vehicles here. 
>> * Dependencies: D-Dashboard

**Add Vehicle** --- _ID_: Add
>>> * Function: A page that allows the user to add a vehicle and specify features to the local database. 
>>> * Dependencies: Inventory

**Delete Vehicle** --- _ID_: Delete
>>> * Function: A page that allows the user to delete a vehicle from the local database. 
>>> * Dependencies: Inventory

**Update Account Info** --- _ID_: D-Update
>> * Function: Allows the user modify their account details (name, email, password, etc.) 
>> * Dependencies: D-Dashboard

**Client Logout** --- _ID_: D-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: D-Dashboard

### **Administrator UI Elements**
***
**Administrator Dashboard** --- _ID_: A-Dashboard 
> * Function: A landing page after login. Hosts a number of features the user can use to do various tasks. 
> * Dependencies: Login

**View Accounts** --- _ID_: Accounts
>> * Function: Displays a list of user accounts currently registered on the app. 
>> * Dependencies: A-Dashboard

**Delete Account** --- _ID_: UserDelete
>>> * Function: Lets the admin delete a user account from the app. 
>>> * Dependencies: Accounts

**Administrator Logout** --- _ID_: A-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: A-Dashboard

## Diagrams

### **Use Case**

![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/150_project_usecase_01.png)

### **Class Diagram**
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/150%20Class%20Diagram.png)

### **Wireframes**
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCarApp%20Home%20Wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20User%20Login%20Wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20User%20Register%20Wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20User%20Reservation%20wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20User%20Search%20wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20User%20Dashboard%20Wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20Dealer%20Dashboard.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20Admin%20Login%20Wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20Admin%20Register%20Wireframe.png)
![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/MyCar%20App%20Admin%20Dashboard%20Wireframe.png)