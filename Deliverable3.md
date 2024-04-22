# 1. Architecture & Data

link: https://drive.google.com/file/d/1nUihAxxtYQ0Qf5SewCE8qw8xTmAvu2-8/view?usp=sharing

In general, we divided all the diagrams in pages in order to be more organized.

## Deployment Diagram

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/56428497-2431-4286-8301-159016bd1b40)

In the first place, we add one new entity in the bandmate zone, which is:

Projects: Which we will use to manage how the users will create the musical projects.

We changed the name of Profile
page for Main (Profile page) in order to match the Component diagram. Here we will manage how the normal user will interact with the rest of the entities.

If we go out of the bandmate zone, we can see that we change the form of the BD SQLite to a
Cylinder.

Finally, we add a new external entity who is NLTK an IA tools for nlp which will be useful at the time to give recommendations to users and projects.

## Component Diagram

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/19f5801c-b687-4630-bcb1-f63f3b567c2f)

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

## Color palette:

For our project, keeping in mind that it is targeting to a wide audience, we have decided to use five different colors, which are:

Yellow: A color that represents confidence and energetic vibes. Yellow will show our users that this site is for people with self-confidence, who are ready to start a new project with them.

Black: the color of our background. We use it due to it being easy on the eye, but also due to the feeling of power and seriousness it conveys. Additionally, black and yellow look good together.

Pink: used due to the feeling of hope and tranquility that it conveys. This color will show our users that this is a place to meet new people without the fear to be judged.

White: A color which contrast black, which we will use for our text. We also chose it to give the page a simplistic aesthetic.

Orange: A color that's similar enough to yellow to maintain the identity of the page, while being different enough to bring variety to the page. As it is meant to be an alternative to the yellow, it serves a similar purpose to it.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/efa60499-1d87-455d-89c2-20c5d00b500e)

## Letters

We will use the font "Figtree". This is a simple and friendly font, which lacks sharp edges, bringing a sense of friendliness to text written on it. Despite this, it is still simple enough to still bring a sense of seriousness to the page, as it isn't too friendly. This is perfect for our goals as we are aiming to look professional without scaring potential users.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/b40f5991-51c3-4640-8c3c-3541f45b80e6)


## Slogan:

We have 2 slogans. One is shorter to use it on the logo, and the other one is longer and will be on the home screen.
The short one is "Musica a un click.". It represents how we plan to give a simple to understand and easy to use service. 
The longer slogan is "Crea tu banda, crea tu musica, crea tu camino.", which is a longer slogan that more clearly shows the purpose of our website in a straight forward manner.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/333b4ac0-e78b-429b-963a-83f1ee6b08f1)

## Logo

Our Logo shows a globe surrounded by our name. This symbolizes how our service will connect people across the world, helping them find exactly who they need to follow their dreams and carrier. We can also see stars in the sky, showing how with the mix of hard work and help from our service you can reach as high as the stars.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/cd10ac37-072d-4d4d-927f-1b5a42b3019f)

## UI KIT

![BANDMATE UI KIT (1)](https://github.com/Pocverdn/Projecto_musica/assets/111385452/f509d1c3-d6e0-4c3f-bd76-ac7a15451071)


## Proof of the main page

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/83e93ce6-966d-43bb-acb2-064d2e884e12)


# 3. Repository

In the repository code.


# Video

https://youtu.be/iN0_rltPDB0

