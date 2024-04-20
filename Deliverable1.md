# 1. Introduction

## 1.1 Purpose

The application aims to streamline the connection among musicians throughout Colombia, regardless of their level of experience, who are seeking to participate in musical projects. It provides an efficient solution for swiftly identifying suitable collaborators for these projects, leveraging advanced search and recommendation tools.

## 1.2 Scope

BANDMATE is designed for musicians of all genres and levels seeking to participate in musical projects, whether in bands, duets, or other collaborations. Its primary goal is to provide an inclusive platform that fosters diversity and quality in musical collaboration while ensuring an efficient and effective search for collaborators for musical projects.


## 1.3 Product overview

## 1.3.1 Product perspective
Bandmate operates as an independent platform designed exclusively for Colombian musicians, providing a comprehensive ecosystem for musical collaboration. As a standalone system, Bandmate facilitates the creation of individual and group profiles, musical project management, and advanced search functionalities. While it is not an element of a larger system, its functionalities align with the overarching goal of connecting musicians and fostering musical collaborations.

## 1.3.2 Product functions

The software under development is named "BANDMATE" and stands out for its key features:

1. Registration and Login:
   - Allows users aged 14 and above to register and log in easily and securely.

2. Profile Creation and Management:
   - Facilitates users in creating and managing comprehensive profiles, where they can add details about their musical experience, the instruments they play, their location, link their social networks, and enhance their profiles with images or videos.

3. Group Creation and Management:
   - Enables the formation and administration of groups within the application, dedicated to musical projects.

4. Musical Offer Creation and Management:
   - Provides the capability to create and manage musical offers, allowing users to initiate the search for their future collaborators.

5. Advanced Search:
   - Offers an advanced search for profiles or projects based on specific criteria, making it easy to identify like-minded collaborators.

6. Messaging Features:
   - Includes messaging functions for effective and seamless communication among users.

## 1.3.3 User characteristics
The application will provide the opportunity for individuals to register without restrictions regarding their educational background, welcoming both those with formal musical education and those without it. Additionally, it will be open to individuals with varying levels of musical experience, whether they have participated in previous projects or are in the early stages of forming their own musical project.

The registration process will be available exclusively for individuals aged 14 and above, and it will be accessible to both men and women residing in Colombia. It is important to emphasize that the application will be specifically designed for Colombian musicians, and registrations from musicians residing outside the country will not be accepted.

## 1.3.4 Limitations
The application may encounter restrictions arising from legal considerations related to copyright, which could limit the reproduction and sharing of certain musical content.

## 1.4 Definitions

1. **SRS:** Software Requirements Specification
1. **BANDMATE:** The name of the software application
1. **Legal Considerations:** Refers to potential restrictions on the application related to copyright laws

# 2. References

A) As we plan to grant our service through a website, the costs we will endure will mostly come from hosting fees, or in the case we decide to host the website directly, they will come from computer maintenance, upkeep and energy bills. The exact price we will be hard to determine as most hosting services will charge us higher fees the more data we require them to store. In the case we decide to host it in our own computers we may require to buy more storage space from them, meaning we will also have to pay if we require more memory, but this won't be rising monthly costs, instead we will only have to pay whenever we need to expand memory space.

B) This is an university project.

C) Many musicians struggle finding bands, and many bands struggle finding members, as the only method they have to find each other is word of mouth, specially outside of professional environments.

D) All of the information will be stored in our servers (or the ones we are renting). We will have a simple password and username (with limited attempts to entry a password in the same username) method for our account security. As the information handled in the site isn't necessarily sensitive, we believe that we don't require high security measures.


# 3. Specific requirements

## 3.1 External interfaces

By the moment the two inputs that we plan to add are a library which is called folium and the rent servers that the university will provide. The library makes it easy to visualize data that's been manipulated in Python, on an interactive map which looks similar to google maps. We are going to use it to show the user the location of other users in Colombia, we will probably present it in a little box on the bottom part of the page.

In this moment we don't have any plans to implement new inputs or outputs, but we will upload them to this page if something comes up.

## 3.2 Functions:

* The filter shall provide users with the ability to search all the musicians based on instruments, gender, genre, years experience and location.

* The filter shall provide users with the ability to search all the musical projects based on genre, location, quantity of integrates and years experience.

* The system shall provide projects leader or moderators with the ability to post offers searching by instruments, gender, genre, years experience and location.

* The system shall provide musicians with the ability to apply to offers created by bands.

* The system should provide musicians with the ability to search for users or music projects by name using a search bar.

* The system shall provide users the ability to log in with their username and password.

* The system shall provide users the ability to register in the web page by entering an email, name, and password.

* Before completing registration, the system must allow users to choose tags representing both their roles and skills.

* The system should provide the users with the ability to upload a profile picture for their main web page.

* The system shall provide users with the ability to write a brief description of themselves and their career to be published on their main web page.

* The system should provide the users with the ability to accept or reject other musician's request to join their project, if and only if they are the project leader or moderator.

* The system shall provide the users with the ability to send messages to each other if and only if both parties agree to start a chat through a verification process.

* The system should provide the users the ability to create offers to join a project to a specific musician according to the project needs, if and only if they have the "Project Leader" or "Moderator" tag.

* The system shall provide the users with the ability to delete previously created offers, if and only if they have the "Project Leader" or "Moderator" tag.

* The system should automatically close offers that have been taken or that have reached their deadline.

* The system shall provide the users with the ability to create their main webpage.

* The system shall provide the users with the ability to see and analyze a map showing, in circles, how many bands of a specific genre are in the cities of their main webpage.

* The system should provide the users with the ability to upload videos to their main webpage.

* The system could be able to recommend an user profiles, projects, or events that have similar tags to theirs.

* The system shall provide the users with the ability to create groups in the website.

* The system shall provide the users the ability to manage the groups they moderate or own, as well as manage the ranks of different members.


## 3.3 Usability requirements

-	The filter shall analyze and show each compatible musical projects or musicians according to their criteria of search.

-	The system should be able to recommend from the pool of offers the offers related to the abilities of the users; for example, if the user plays guitar, then they will receive offers where they can play it, this via recommending algorithms.

-	The system should be able to recommend from the pool of musical projects, the projects with similar tags that the users; for example, if they like to play rock, then in the recommends will appear rock projects, this via recommending algorithms.

-	The system should be able to recommend, from the pool of musicians, the musicians with similar tags that the project’s current offer.

-	The system should provide the user with the ability to customize their user page, with background images, user photos, videos, etc. 



## 3.4 Performance requirements.

-	The system should support a total of 250 simultaneous users in the servitors.

-	The system should support 4 types of information: images, videos, text, and gifs.


-	The system shall send a notification by email to the project’s leader and moderator immediately a musician applies for the offers. 

-	The system shall send a notification sound immediately somebody send a message.


-	The system should provide the users with the ability to keep a chat in real time with a short responsive time between each message.


## 3.5 Logical database requirements:


-	The filter should be able to search users with: name(String), instruments(String), gender(String), genre(String), years experience(int) and location(String).

-	The filter should be able to search projects with: genre(String), location(String), quantity of integrates(int) and years experience(int).

-	The system should be able to related each user page to its user and, at same time, to their images, videos, and descriptions.

-	The system shall keep the offer’s information 2 weeks before it expired. 

-	The system shall define an entity “musician” with attributes such an id, name, email, password, music genre, gender, location, years experience, instruments.

-	The system shall define an entity “Musical Project”  with attributes such an id, name, music genre, location, years experience.

-	The system should establish a daily backup routine and define steps for data recovery in case of a system failures.


## 3.6 Design constraints:

-	The system’s pages should be responsive and adaptable to different screen sizes and resolutions.
-	The software shall adhere to copyright laws and licensing agreements for the distribution and use of musical content.
-	The system should provide the user with the ability to create a musical project if and only if they have at lest other musicians to created it.

# 4. Video

## https://youtu.be/S5Ov4L5AVEc