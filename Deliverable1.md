# 1. Introduction

## 1.1 Purpose

The application aims to streamline the connection among musicians throughout Colombia, regardless of their level of experience, who are seeking to participate in musical projects. It provides an efficient solution for swiftly identifying suitable collaborators for these projects, leveraging advanced search and recommendation tools.

## 1.2 Scope

BANDMATE is designed for musicians of all genres and levels seeking to participate in musical projects, whether in bands, duets, or other collaborations. Its primary goal is to provide an inclusive platform that fosters diversity and quality in musical collaboration while ensuring an efficient and effective search for collaborators for musical projects.


## 1.3 Product overview

## 1.3.1 Product perspective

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


# 2. References

A) As we plan to grant our service through a website, the costs we will endure will mostly come from hosting fees, or in the case we decide to host the website directly, they will come from computer maintenance, upkeep and energy bills. The exact price we will be hard to determine as most hosting services will charge us higher fees the more data we require them to store. In the case we decide to host it in our own computers we may require to buy more storage space from them, meaning we will also have to pay if we require more memory, but this won't be rising monthly costs, instead we will only have to pay whenever we need to expand memory space.

B) This is an university project.

C) Many musicians struggle finding bands, and many bands struggle finding members, as the only method they have to find each other is word of mouth, specially outside of professional environments.

D) All of the information will be stored in our servers (or the ones we are renting). We will have a simple password and username (with limited attempts to entry a password in the same username) method for our account security. As the information handled in the site isn't necessarily sensitive, we believe that we don't require high security measures.


# 3. Specific requirements

## 3.1 External interfaces



## 3.2 Functions:

-	user should be able to edit their profiles.
-	Group profiles should be able to publish offers with the requirements they want in musicians/users.
-	Group profiles should be able to accept or deny offers.
-	Users should be able to message other users.
-	A group account should be able to edit offers.
-	A group account should be able to delete an offer.
-	The system should automatically close offers that have expired.
-	Anyone using the website (be it users or guest) should be able to search for users using a filter according to music specifications.
-	Users should be able to search groups to apply to them.
-	Users should be able to apply to multiple offers.
-	Anyone using the website should be able to search for groups and users using their name.
-	Users should be able to register, log in and log out of the service.
-	The user should be able to add certain tags to their account.
-	While searching with filter, the user should be able to choose to search either groups or bands.
-	Groups should have the option to publish offers that only users who fulfill the requirements would be able to see.


## 3.3 Usability requirements

-	The filter shall analyze and show each compatible musical projects or musicians according to their criteria of search.

-	The system should be able to recommend from the pool of offers the offers related to the abilities of the users; for example, if the user plays guitar, then they will receive offers where they can play it, this via recommending algorithm.

-	The system should be able to recommend from the pool of musical projects, the projects with similar tags that the users; for example, if they like to play rock, then in the recommends will appear rock projects, this via recommending algorithm.

-	The system should be able to recommend, from the pool of musicians, the musicians with similar tags that the project’s current offer.

-	The system should provide the user with the ability to customize their user page, with background images, user photos, videos, etc. 



## 3.4 Performance requirements.

-	The system should support a total of 250 simultaneous users in the servitors.

-	The system should support 4 types of information: images, videos, text, and gifs.


-	The system shall send a notification by email to the project’s leader immediately a musician applies for the offers. 

-	The system shall send a notification sound immediately somebody send a message.


-	The system should provide the users with the capacity to keep a chat in real time with a short responsive time between each message.


## 3.5 Logical database requirements:


-	The filter should be able to search projects and users with: number of events (int), location (string), music genre (string), number of musicians present in the musical projects (int, bands), instruments (string, musicians) and number of bands that a player was previously in.

-	The system should be able to related each user page to its user and, at same time, to their images, videos, and descriptions.

-	The system shall keep the offer’s information 2 weeks before it expired. 

-	The system shall define an entity “musician” with attributes such an id, name, password, music genre, gender, location, number of events participated, number of bands participated, instruments and tags.

-	The system should establish a daily backup routine and define steps for data recovery in case of a system failures.





## 3.6 Design constraints:



-	The system’s pages should be responsive and adaptable to different screen sizes and resolutions.
-	The software shall adhere to copyright laws and licensing agreements for the distribution and use of musical content.
-	The system should provide the user with the ability to create a musical project if and only if they have at lest other musicians to created it.
