# Project Requirements
## Glossary
* User: A person interacting with the platform, including both guests who view content and registered users with accounts.
* Guest: A user who can only view content in read-only mode without creating an account or interacting with features like quizzes or forums.
* Registered User: A person who creates an account, whether or not they actively interact with quizzes, forums, or other features of the platform.
* Admin: A super registered user with special permissions to manage and oversee forums, quizzes, and users when needed. They have more control than regular users.

* Username: Used for login purposes.
* Nickname: Publicly visible name; used in forums, comments, etc.

* Login: Users can access the application or website by entering their username and password.
* Authentication: The steps of establishing identity and verifying permission to access the platform.
* User Level: A classification that indicates a user's proficiency level in a language, helping to tailor learning experiences to their skills (e.g., beginner, intermediate, advanced).
* Profile Page: A page that displays a user's quizzes, favourite quizzes, forum interactions, and personal stats.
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
# 1.1 Account Management Subsystem Requirements

## 1.1.1 Guest Requirements
* Guests shall be able to sign up.
* Guests may need to verify their email when they sign up.
* Guest may be able to reset their passwords through the 'Forget Password' functionality.
* Guest shall be able to log in.

## Logged-in User Requirements
* Logged-in Users shall be able to log out.
* Logged-in Users shall be able to view their profile.
* Logged-in Users shall be able to change their password.
* Logged-in Users shall be able to view their bookmarked forum posts while viewing their profile.
* Logged-in Users shall be able to view their bookmarked quizzes while viewing their profile.
* Logged-in Users shall be able to view their own forum posts while viewing their profile.
* Logged-in Users shall be able to change their profile picture while viewing their profile.
* Logged-in Users shall be able to view their own created quizzes while viewing their profile.
* Logged-in Users shall be able to view their own solved quizzes & results while viewing their profile.
* Logged-in Users shall be able to view their followers while viewing their profile.
* Logged-in Users shall be able to view the people following them while viewing their profile.
* Logged-in Users shall be able to search for other users using their nicknames.
* Logged-in Users shall be able to go to the quiz page when viewing a quiz in someone's profile.
* Logged-in Users shall be able to go to the forum post when viewing a post in someone's profile.
* Logged-in Users shall be able to follow other users.
* Logged-in Users shall be able to unfollow other users.
* Logged-in Users shall be able to view the created, solved quizzes and the forum posts of another user when viewing their profile.
* Logged-in Users shall be able to view the following/followers of another user from their profile.


## 1.1.3 Admin Requirements
* Admins shall be able to do everything that a user can.
* Admins shall be able to ban users.

# 1.2 Quiz Subsystem Requirements

## 1.2.1 Guest Requirements
* Guests shall be able to view the quiz feed.
* Guests shall be able to see quiz statistics and details.
* Guests shall be able to search for quizzes.

## 1.2.2 Logged-in User Requirements
* Logged-in Users shall be able to do everything that guests can.
* Logged-in Users shall be able to create a quiz.
* Logged-in Users shall be able to add questions to a quiz with the help of Lexvo while creating a quiz.
* Logged-in Users shall be able to add tags to a quiz (including difficulty tags) while creating a quiz.
* Logged-in Users shall be able to take a quiz.
* Logged-in Users shall be able to cancel a quiz while taking it.


## 1.2.3 Admin Requirements
* Admins shall be able to do everything that a logged-in user can.
* Admins shall be able to delete a quiz.
* Admins shall be able to change the tags of a quiz.

# 1.3 Forum Subsystem Requirements

## 1.3.1 Guest Requirements
* Guests shall be able to view the forum feed.
* Guests shall be able to view the posts under a forum thread.
* Guests shall be able to search for forum threads.

## 1.3.2 Logged-in User Requirements
* Logged-in users shall be able to do everything that a guest can.
* Logged-in users shall have their feeds customized.
* Logged-in users shall be able to create new threads in the forum.
* Logged-in users shall be able to add tags to the thread while creating new threads in the forum.
* Logged-in users shall be able to create new posts under threads.
* Logged-in users shall be able to bookmark posts in the forum. 
* Logged-in users shall be able to delete their own posts.
* Logged-in users shall be able to like/unlike posts.


## 1.3.3 Admin Requirements
* Admins shall be able to do everything that a logged-in user can.
* Admins shall be able to delete any thread. 
* Admins shall be able to delete any post.
* Admins shall be able to adjust the tags of a thread.


## 2. Non-functional Requirements

<details>
<summary>2.1 Availability and Reliability Requirements</summary>
<br>

* The project should be available in English and Turkish (to cater to beginner level learners as well).
* Should set up backups to protect against data loss and quickly fix any problems if data gets corrupted or lost.
* The platform must be capable of accommodating a minimum of 100 simultaneous user actions.
</details>


<details>
<summary>2.2 Performance</summary>
<br>

* The system shall respond to requests within 3 seconds.
* The system should be capable of handling up to 100 requests per second
* The platform must maintain a minimum uptime of 99%.
</details>

<details>
<summary>2.3 Security</summary>
<br>

* Passwords maintained in the system's database will be secured through encryption
* Private personal information of users (their email(s) and password) shall be concealed from other members
* The system should allow only strong passwords for user accounts, combining letters, numbers, and symbols
* The system will utilize the HTTPS protocol
* Unique and valid emails should be used. The system will ensure email validity by sending verification emails.
</details>


<details>
<summary>2.4 Compatibility</summary>
<br>

* Compatibility with popular web browsers like Google Chrome, Safari is ensured for the project. 
* The users shall be able to enter the system from a smartphone or tablet, both through the Android app and through a web browser.
* It should be compatible with different popular Operating Systems.
</details>
