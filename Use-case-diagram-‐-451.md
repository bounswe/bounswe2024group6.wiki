## Use Case Diagram Explanation

The use case diagram showcases the system architecture divided into three main subsystems: **Quiz App**, **Forum App**, and **Account Management**. Each subsystem includes a set of functionalities (use cases) and specifies which user roles can access them. The three main actors interacting with the system are **Guest**, **Registered User**, and **Admin**.

### 1. Quiz App Subsystem
  **Guest**: Can browse quizzes and search for quizzes. Browsing quizzes includes the extended functionality of searching.
  **Registered User**: In addition to browsing and searching for quizzes, a registered user can take quizzes, create new quizzes, and delete quizzes they have created.
  **Admin**: Can delete any quiz within the system.

**Use Cases**:
  *Browse Quizzes*: Guests and registered users can view available quizzes.
  *Search Quizzes*: A more refined functionality under browse quizzes, allowing users to find quizzes based on search criteria.
  *Take Quiz*: Registered users have the option to take quizzes.
  *Create Quiz*: Registered users can add new quizzes to the system.
  *Delete Quiz*: Both registered users and admins have the ability to delete quizzes, but admins can delete any quiz while users can only delete the ones they have created.

### 2. Forum App Subsystem
  **Guest**: Can browse threads and search for threads and posts. Browsing threads allows guests to view posts under specific threads.
  **Registered User**: In addition to guest capabilities, registered users can create threads, create posts under a thread, add tags to threads, and delete their own posts.
  **Admin**: Has the ability to delete any post and any thread.

**Use Cases**:
  *Browse Threads*: Allows users to view existing threads.
  *Search Threads*: An extended functionality under browse threads, allowing users to filter threads by search.
  *Browse Posts under a Thread*: Linked to browsing threads, this enables users to view posts under a selected thread.
  *Create Thread*: Registered users can start new discussion threads.
  *Create Post under a Thread*: Registered users can contribute to discussions by posting in threads.
  *Add Tags to a Thread*: Registered users can tag threads with relevant keywords.
  *Delete Own Post*: Registered users can delete posts they have made.
  *Delete Any Post*: Admins can delete any post across the forum.
  *Delete Any Thread*: Admins have the authority to delete any thread within the forum.

### 3. Account Management Subsystem
  **Guest**: Can sign up to become a registered user.
  **Registered User**: Can view profiles, follow other users, and change their profile information.
  **Admin**: Has the authority to ban users.

**Use Cases**:
  *Sign Up*: Guests can create an account to become registered users.
  *View Profile*: Registered users can view their profile or the profiles of other users.
  *Change Profile*: Users can update their profile information, which extends the view profile functionality.
  *Follow User*: Registered users can follow other users to stay updated on their activities.
  *Ban User*: Admins have the power to ban any user from the system.

### Summary
The diagram effectively captures how different user roles interact with the system. Guests have limited access to browsing and viewing content, while registered users can participate more actively by creating, posting, and managing content. Admins hold the highest level of control, with the ability to delete or ban as necessary across all subsystems.


![373877529-3c0bacc9-2255-43d4-9cd8-bc6bdc6e650d](https://github.com/user-attachments/assets/6f982d7d-eabc-4437-bf66-32856747bc51)
