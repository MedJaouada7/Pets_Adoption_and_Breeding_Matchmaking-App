# Pawfect Match : Animal adoption and breeding matchmaking app

This document contains **a general description** of the app "Pawfect Match", a mobile application that I conceptualized and implemented. You will also find **UML diagrams** of the app, **the frameworks and tools** used for its implementation, a description of its **software architecture**, and finally **a video demo** showcasing all of its features.

### The code and commit history of the app are in another private repository. Contact me if you would like access.

## General description

**Pawfect Match** is a mobile app inspired by modern-day dating applications (such as Tinder). Just like these apps, it is based on the concept of swiping through user profiles within a preferred distance and according to selected conditions.  
- A swipe to the right indicates that the user likes the suggested profile.  
- A swipe to the left indicates disinterest.  

If two users both swipe right on each other, a match is created. They are informed of the match and can then chat with each other.  

What sets Pawfect Match apart is its purpose : it is not intended for people seeking dates, but for **pet owners and adopters**. 

A pet owner can look for:  
- Another pet (of the same species) to breed with their pet.  
- An adopter to adopt their pet.

A pet adopter can look for :
- A pet to adopt. 

One of the main challenges I faced was the **modeling of the app**. Unlike dating apps, the user (if they are a pet owner) is not swiping for themselves but on behalf of their pet(s). Since one user may own multiple pets, they are effectively swiping on behalf of multiple entities.  

**The solution:** before swiping, a pet owner must select one of their pets. They are then redirected to the swiping page, where suggested profiles are fetched based on the owner’s location, distance preference, and characteristics of the selected pet. For example, in the case of breeding:  
- Only pets that are for breeding are suggested.  
- The suggested pet must be of the opposite sex.  
- The pets must be of the same species.  
- Neutered or special-needs pets cannot be suggested for breeding.
- etc.

The app also includes a **chat feature** for matched profiles. For breeding:  
- When two owners match on behalf of their pets, each can find the match in the chat page.  
- Each match is represented with the matched pet’s photo, its name, and the owner’s first and last name.  
- Selecting a match opens a conversation page where the owners can chat.  
- In the case of adoption, the adopters are reprsented with their profile picture, their first and last name.

All users are required to **create an account**. During sign up :  
1. They first provide basic information about themselves (first name, last name, email, distance preference, etc.).  
2. They then choose a **user type**: Pet Owner or Adopter.  

- **If Pet Owner:** they must add at least one pet. For each pet, they answer questions (basic info, appearance, health, etc.), and specify whether the pet is available for breeding or adoption. Future match suggestions are then tailored accordingly.  
- **If Adopter:** they answer adopter-specific questions (outdoor space, other pets number and species, distance preference, etc.), and the app would later on suggest suitable pets for adoption.  


## UML diagrams
### Usecase Diagram
Below is the Use Case diagram showing the main features of the app. 

<p align="center">
  <img src="ReadMe_Images/UC Diagram.jpg" />
</p>

### Class Diagram
Below is the Class diagram showing the different classes, their attributes, and their relationships, which form the basis of the app’s database structure.  
 

<p align="center">
  <img src="ReadMe_Images/Class Diagram.jpg" />
</p>

## Software architecture of the app
The app follows a **3-tier client–server architecture**, which separates responsibilities across three distinct layers :
* **The Presentation layer :** Developed in React Native with Expo, it is responsible for the user interface. Users interact with it directly. It handles display, receives user input, performs input validation, and sends the data to the application (logic) layer for processing, then displays the results back to the user.
* **The Application (Logic) layer :** Implemented with Node.js and Express, exposing RESTful APIs that handle requests from the frontend, manage authentication, enforce business rules (e.g., matching pets with suitable adopters), and serve images or documents.  
* **The Data layer :** Uses a SQLite database to persistently store structured information (users, pets, matches). Media files (e.g., photos, PDFs) are stored in a local directory, with file names referenced in the database and served through Express.  


This separation ensures that the **frontend** focuses on user experience, while the **backend** securely and efficiently manages logic and data access.  


## Frameworks and Tools

In order to implement the app i have used :
* **React Native :** A JavaScript-based mobile app framework that allows building natively rendered mobile apps for iOS and Android. In my case, I used it to build the frontend of the app, with TypeScript as the main language. Although React Native supports both iOS and Android, I have only tested the app on Android.
* **Expo :** A set of tools and services that streamline the development of React Native applications. I used it for routing, navigation, and handling much of the native project setup and configuration, which allowed me to focus more on application logic and less on platform-specific details. It also provides the **Expo Go** mobile app, which I used to test my app on an actual Android device.
* **Express JS :** A minimal and flexible Node.js web application framework designed for backend development. I used it to build the application (logic) layer of the app and its APIs.
* **SQLite :** A lightweight and self-contained relational database management system. I chose it as the DBMS for the app because of its quick setup. However, if I were to deploy the app, I would use a more robust and scalable DBMS.
* **Socket.io :** An event-driven library for building real-time, bi-directional web applications, enabling constant communication between a web client and server. It provides features such as automatic reconnection, server-side broadcasting, and room management. I used it to implement the chat feature of the app, allowing users to exchange messages in real time.

## Video Demo
Please click the following link to view the application's video demonstration :
https://drive.google.com/file/d/1Yzrifv57uU4cyilBEQCCX9AksGWdN7OR/view?usp=drive_link 
