# 1. Architecture & Data

In general, we divided all the diagrams in pages in order to be more organized.

## Deployment Diagram

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/1b0f72b3-33bd-4e1d-812a-bd4f62b448fe)

In the first place, we add one new entity in the bandmate zone, which is:

Projects: Which we will use to manage how the users will create the musical projects.

We changed the name of Profile
page for Main (Profile page) in order to match the Component diagram. Here we will manage how the normal user will interact with the rest of the entities.

If we go out of the bandmate zone, we can see that we change the form of the BD SQLite to a
Cylinder.

Finally, we add a new external entity who is NLTK an IA tools for nlp which will be useful at the time to give recommendations to users and projects.

## Component Diagram

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/e403c368-d7f5-4fd5-9c1b-c85d4cbb2fb6)

We change the name of the Authentication and user entities to Login/Register and Main (User page) in order to match with the Deployment Diagram.

We delete the actions of search and filter that were connected to users and projects with each other. To solve that, we created the entity Filter, and we connected it with Main with the same actions that were deleted previously.


We add on filters to the actions to see the profile pages of users and projects.

We add in five actions:

One to see the request of the user for offers that they created previously; another to close the offer when the expiration day is reached; two to accept and reject requests; and finally, one to start a conversation with the candidate.

We add an action to send personal invitation to user in order to the owners of a project can invite their personal friends in an easier way.

## Data model

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/b02a7958-ebe8-4c2e-a5ac-1f7611dafaec)

We didn't make changes in this model (At the moment)


# 2. Corporate Image

