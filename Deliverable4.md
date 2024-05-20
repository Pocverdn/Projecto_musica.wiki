# 1. Project requirements

| ID  | Requirements | Developed? |
| ---------- | --------- | -- | 
| Rf21  | Manage and moderate projects  |yes|
| Rf20  | Create projects  |yes|
| Rf19  |Recomend profiles |no|
| Rf18  | upload video in profile page  |no|
| Rf17  | map where are represent how many bands of a specific genre are in the cities  |yes|
| Rf16  | Main Page  |yes|
| Rf15  | Automaticly close offers |no |
| Rf14  | Send messages  |no |
| Rf13  | Delete Offers  |yes|
| Rf12  | Accept or reject musician's requests.  |yes|
| Rf11  | Provide a brief description on their main web page  |yes|
| Rf10  | Upload a profile photo  |yes|
| Rf08  | Choose tags on the register  |yes|
| Rf07  | Register page  |yes|
| Rf06  | Login page  |yes|
| Rf05  | Front-end Pages   |yes|
| Rf04  | Apply Offers available  |yes|
| Rf03  | Musician search and filter  |yes|
| Rf02  | Music project search and filter  |yes|
| Rf01  | Search by name  |yes|

# 2. Infographic

![Infographic](https://github.com/Pocverdn/Projecto_musica/assets/111385452/cdedb5a3-17c5-40a4-b9d3-189aa8c06335)

# 3. System design

https://drive.google.com/file/d/1nUihAxxtYQ0Qf5SewCE8qw8xTmAvu2-8/view?usp=sharing

## Deployment Diagram

In this case, we don't have to change anything, but we highlight in green the things that we won't implement in this iteration. However, if the project continues in the future, we could implement them.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/7cc2b1cc-ff07-4074-8b10-9da529752285)

## Component Diagram

In the Component Diagram, we have the same situation. We keep everything, but we decided to highlight in green the things that we won't implement in this iteration. However, if the project continues in the future, we could implement them.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/bf84137d-d6fa-498b-af69-adff507acf44)

## Data Diagram

In the Data diagram we decided to highlight in green the things that we won't implement, for example the message system. But additional to this, we add new variables in different entities, for example:

### User:
We add three new variables where the user has to enter their name, surname, and a band, which is a large text field containing the names of the bands the user plays in. With this, we know which bands to show in the group. Additionally, we delete the variable 'video' because it could represent a big data problem in the future.

### Project: 
Here we only add a new variable where the system enters the email of the owner project to the variable email.

![image](https://github.com/Pocverdn/Projecto_musica/assets/111385452/d2c51553-4802-40f7-9b24-fee07a9f7b85)


# 4. Usability analysis

![WhatsApp Image 2024-05-19 at 11 56 03 AM](https://github.com/Pocverdn/Projecto_musica/assets/111385452/94ddbda8-c053-4be8-b16f-ad258149383a)


# 5. future work
In a future we planb to add a recomendation system for the offers, that will allow project leaders to invite users directly.
A way for the users to chat with each other. Be it through direct messages or through chats attached to the projects. We are even considering making group chats that won't required projects to funtion.
We also plan to improve the project system by adding group roles for easier management and reducing the work load on group owners.
This sytem could also be used for roles that don't have extra funtions asigned to them, but that convey information none the less, such as naming a project memeber as an "organiser" or making roles based on their position on the band.
We are also considering expanding the information conveyed on the map. We are still unsure about the exact details of how we will do it, but we plan on making it avaible for the user to search for convinations of tags (for example for the mpa to show you the amount of male guitarrist with 5 years of expirience) in the map.


# 6. Repository

In the repository code.

# 7. Video

https://youtu.be/-AjPXQzE5SE


Internal IP of the project: 10.128.0.2 (This is not the link)