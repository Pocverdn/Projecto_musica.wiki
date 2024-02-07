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
