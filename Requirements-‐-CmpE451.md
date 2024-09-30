# Project Requirements (Draft)
## Glossary
* User: A person interacting with the platform, including both guests who view content and registered users with accounts.
* Guest: A user who can only view content in read-only mode without creating an account or interacting with features like quizzes or forums.
* Registered User: A person who creates an account, whether or not they actively interact with quizzes, forums, or other features of the platform.
* Admin: A super registered user with special permissions to manage and oversee forums, quizzes, and users when needed. They have more control than regular users.
* Login: Users can access the application or website by entering their username and password.
* Authentication???: The steps of establishing identity and verifying permission to access the platform.
* User Level: A classification that indicates a user's proficiency level in a language, helping to tailor learning experiences to their skills (e.g., beginner, intermediate, advanced).
* Profile Page: A page that displays a user's quizzes, favorite quizzes, forum interactions, and personal stats.
* Quiz: A tool for learning a language that can be provided by the app or created by users using provided quiz creation tools. It has one or more questions on a topic.
* Question: A prompt in a quiz that asks for an answer. It can be a multiple-choice question or require a written response which helps users test their knowledge in language learning.
* Forum: A platform where users can share posts and comment on others about language learning.
* Forum Post: An entity in the forum where users can ask questions or share information about language learning.
* Comment: A response that can be an answer to a question, a question itself, or feedback on the information shared, but must relate to the topic of the post.
* Misinformation Tag: A label that can be added to incorrect quizzes, misleading questions, or forum posts and comments that contain false information.
* Hateful Speech Tag: A tag that can be added to forum posts which contains hate speech, slang, racist discourses etc.
* Forum Tag: A label used to categorize forum posts. (e.g., #question, #information, #meme).
* Quiz Tag: A label used to categorize quizzes, helping users identify the topic or type of quiz (e.g., #grammar, #vocabulary, #culture).
* Quiz Difficulty Tag: A label used to indicate the level of challenge of a quiz, helping users choose quizzes that match their skill level (e.g., #easy, #medium, #hard).


## 1. Functional Requirements 
-----------------------------------------------------------
### 1.1 User Requirements

<details>
<summary>1.1.1 Registration and Login-Logout Requirements</summary>
<br>

* Users shall provide their unique username, secure password and e-mail adresses for registration.
* Users shall provide another e-mail adress for recovery. ????
* Users shall verify their e-mail adress.
* Users shall be able to log in to the application or website by inputting their username and password.
* Users shall be able to reset their password using their e-mail as a recovery option or current password.
* Registered user shall safely logout from the application or website. 
* It should be possible to register or login to the web or application using other login\registration options which requires services like Google Sign-In.

</details>

<details>
<summary>1.1.2 Account Requirements</summary>
<br>

* Accounts shall have a publicly available, unique nickname.
* Accounts should have a publicly available avatar.
* Accounts shall have a list of created quizzes and submitted posts on the forum.

</details>

<details>
<summary>1.1.3 Registered User Requirements</summary>
<br>

* Registered users shall be able to view, solve and create quizzes. 
* Registered users shall be able to view and comment on existing posts, submit new posts on the forum. 
* Registered users shall be able to edit their account information.

</details>

<details>
<summary>1.1.4 Guest User Requirements</summary>
<br>

* Guest users shall be able to display the existing quizzes but shall not be able to create new quizzes, or solve the existing ones.
* Guest users shall be able to view existing posts on the forum but shall not be able to submit new posts on the forum and comment on the existing posts. 

</details>




### 1.2 System Requirements

<details>
<summary>1.2.1 Searching and Sorting Requirements </summary>
<br>

* Architectural trends should be able to be searched using keywords or specific queries.
* Results should be allowed to be sorted based on relevance, date, popularity, or other relevant factors.
* Results should be allowed to be filtered based on criteria such as time period, geographical location, architectural style, etc.
* Functionality should be implemented to save search history for users and provide an option to revisit previous searches.
* Users should be able to do semantic search. Providing a keyword they should get the result for closest query.
</details>

<details>
<summary>1.2.2 Integration Requirements </summary>
<br>

* Integration with the Wikidata API should be implemented to fetch relevant data about architectural trends, ensuring proper handling of API requests and responses.
* Caching mechanisms should be implemented to optimize performance and reduce the load on the Wikidata API by storing frequently accessed data locally.

</details>

<details>
<summary>1.2.3 Post Requirements </summary>
<br>

* A post should contain 3 sections: Style, Architect, Building.
* Under the Style section, relevant information about the stylistic part of the building should be included.
* Under the Architect section, general information about the architect, the trends they are associated with, and an image of the architect should be provided.
* Under the Building section, information about the building and a picture should be included.
* At the bottom of the page, a map should be displayed showing the location of the building.
* Posts should have the functionality to be liked and disliked.
</details>
