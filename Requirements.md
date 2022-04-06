# Glossary

_Plese keep alphabetic order while editing._

- **_Admin_**: The administrator of the platform who is responsible for evaluating reports of users, verifying doctor profiles and maintaining the system.

- **_Activity history_**: Information of creating posts, comments, giving upvotes, downvotes shown in the profile of a registered member.

- **_Article_**: Wiki contents in which registered users give information about medical-related subjects. Articles may be about ilnneses, drugs, therapeutic approaches etc.

- **_Article proposal_**: Proposal of an article by members before this article is approved by a doctor. Articles written by a member is not published before they are approved by a doctor.

- **_Article approval_**: Approval of an article written by a member. These articles should be approved by a doctor to be published.

- **_Article-owner_**: Registered user who creates the article in the _Articles_.

- **_Articles_**: A platform in the project where doctors can write articles about any medical subject.

- **_Ban_**: Prohibiting users from accessing their accounts. Banned accounts can not be used by their owners and can not be seen by other users.

- **_Category_**: One of the major disciplines in medicine, e.g: Neurology, Pulmonology, Cardiology, etc. 

- **_Chatbot_** A software application used to conduct an on-line chat conversation with users.

- **_Comment_**: Responses given by registered users to a post.

- **_Discussion thread_**: A forum content in which registered users can ask questions, make suggestions or reviews about medical-related subjects and other registered users can create comments below that. *It consists of one post and zero or more comments*.

- **_Doctor_**: A registered user who has registered as a doctor and has verified that he/she is a doctor.

- **_Downvote_**: A feature in the forum where registered users can use when they think a post or a comment does not contribute to the discussion, or they don't like or don't endorse it. 

- **_Follow_**: To be interested about a tag/category and want to track new discussion threads and articles about this tag/category. 

- **_Forum_**: A platform in the project where registered users can ask questions, make suggstions or discussions about medical issues by discussion threads.

- **_Guest User_**: A user who hasn't registered to the application and does not have an account.

- **_Home Page_**: The first page users see when they open the website/app. It is a personalized page for registered users including recent discussion threads and articles about their followed tags.

- **_Medical History_**: A member's past illnesses, allergies, chronic diseases, undergone operations, and used drugs. Registered users can add these information to their profile pages.

- **_Member_**: A registered user who has registered as a member.

- **_Notification Preferences_**: A registered user's choices of whether or not getting notifications about his/her posts, or his/her comments, or his/her articles.

- **_Personal Information_**: A registered user's full-name, location, medical history, weight, height and age informations.

- **_Post_**: Starting content of a discussion thread in which a registered user can ask question about his/her desease, make suggestion or review of his/her medical experiences. It has a title and a body.

- **_Post-owner_**: Registered user who creates the post in the forum.

- **_Private Personal Information_**: Personal information that is not visible to any user in the system other than the owner of the information.

- **_Protected Personal Information_**: Personal information that is only visible to the doctors in the system.

- **_Public Personal Information_**: Personal information that is visible to all the users in the system.

- **_Registered User_**: A user who has registered to the application and has an account. It is an abstract user type. Registered Users are divided into two sub-categories: _Doctor_ and _Member_.

- **_Tag_**: A label that is about any medical subject or experience such as diseases, drugs, parts of bodies, etc.

- **_Unfollow_**: Leave following a tag/category.

- **_Upvote_**: A feature in the forum where registered users can use when they think a post or a comment contributes to the discussion, or they like or endorse it. 

- **_User_**: Someone who uses the application. Users are divided into two sub-categories: _Registered User_ and _Guest User_.

- **_Username_**: Name that members use in the website and app.

- **_Valid username_**: A username which includes alphanumerical characters and which is distinct from other usernames.
  

# 1. Functional Requirements

## 1.1 User Requirements

* ### 1.1.1 User Profile

    * ### 1.1.1.1 Sign-up

        * **1.1.1.1.1** Registered users shall select their user types (Doctor-Member) while registering.
        * **1.1.1.1.2** Doctors shall prove that he/she is a doctor by providing a document while registering.
        * **1.1.1.1.3** Members shall prove that they are a real person with authentication while registering.
        * **1.1.1.1.4** Doctors shall provide their real name.
        * **1.1.1.1.5** Members shall provide a public and valid username.
        * **1.1.1.1.6** Registered users shall have a secure password which is longer than 8 characters and contains at least one upper-case, one lower-case, one special character and one number while registering.
        * **1.1.1.1.7** Registered users shall register their unique phone number to the system while registering.
        * **1.1.1.1.8** Registered users shall confirm their phone number via text message authentication while registering.
        * **1.1.1.1.9** Registered users shall register their unique e-mail to the system while registering.
        * **1.1.1.1.10** Registered users shall confirm their e-mail addresses via e-mail authentication while registering.
        * **1.1.1.1.11** Registered users shall register their date of birth to the system while registering.
        * **1.1.1.1.12** Registered users shall be able to register their medical history to the system while registering.
        * **1.1.1.1.13** Doctors should be able to provide a profile picture while registering.
        * **1.1.1.1.14** Members should be able to select an avatar while registering.
        * **1.1.1.1.15** Registered users shall be able to make their personal information public/private/protected while registering.
        * **1.1.1.1.16** Doctors shall provide categories that they are specialized while registering.
       
    * ### 1.1.1.2 Sign-in & Sign-out

        * **1.1.1.2.1** Members shall be able to sign-in to the system using their nickname, e-mail or phone number and their password.
        * **1.1.1.2.2** Doctors shall be able to sign-in to the system using e-mail or phone number and their password.
        * **1.1.1.2.3** Registered users shall be able to sign-in if they forgot their password with _forgot password_ mechanism.
        * **1.1.1.2.4** Registered users shall be able to sign-out.

    * ### 1.1.1.3 Profile Pages

        * **1.1.1.3.1** Registered users shall have profile pages.
        * **1.1.1.3.2** Registered users shall have their user type (Member or Doctor) visible in their profile pages.
        * **1.1.1.3.3** Members shall have their usernames visible in their profile pages.
        * **1.1.1.3.4** Doctors shall have their real names visible in their profile pages.
        * **1.1.1.3.5** Registered users shall have their posts visible in their profiles. 
        * **1.1.1.3.6** Registered users shall be able to see their activity history in their profile pages.
        * **1.1.1.3.7** Doctors shall have icons in their profiles showing that their accounts are verified.
        * **1.1.1.4.8** Doctors shall have the name of the hospitals that they work most recently in their profile pages.    

    * ### 1.1.1.4 Settings
      
        * **1.1.1.4.1** Registered users shall be able to access settings page from their profile page. 
        * **1.1.1.4.2** Doctors shall be able to add/delete/change profile pictures.
        * **1.1.1.4.3** Members shall be able to add/delete/change avatars.
        * **1.1.1.4.4** Registered users shall be able to modify their personal information. 
        * **1.1.1.4.5** Members shall be able to modify their usernames to other valid usernames.
        * **1.1.1.4.6** Registered users shall be able to make their personal information public/private/protected.
        * **1.1.1.4.7** Registered users be able to delete their accounts.
        * **1.1.1.4.8** Registered users be able to modify their passwords confirming their old passwords.

    * ### 1.1.1.5 Following Tags/Categories
        * **1.1.1.5.1** Registered users shall be able to follow tags and categories.
        * **1.1.1.5.2** Registered users shall be able to view their followed tags and categories.
        * **1.1.1.5.3** Registered users shall be able to unfollow previously followed tags and categories.

* ### 1.1.2 Platforms

    * ### 1.1.2.1 Forum

        * **1.1.2.1.1** Registered users shall be able to create discussion threads by creating a post in the forum.
        * **1.1.2.1.2** Registered users shall add a title and body while creating a post.
        * **1.1.2.1.3** Guest users shall not be able to create any posts. 
        * **1.1.2.1.4** Guest users shall not be able to comment on any posts in the forum.
        * **1.1.2.1.5** Users shall be able to see discussion threads.
        * **1.1.2.1.6** Registered users shall be able to create a comment in a discussion thread.
        * **1.1.2.1.7** Registered users shall be able to add images to their posts and comments.
        * **1.1.2.1.8** Registered users shall be able to add geo-location information to their posts and comments.
        * **1.1.2.1.9** Registered users shall be able to add tags to their posts.
        * **1.1.2.1.10** Doctors shall be able to add or remove tags from an existing post.
        * **1.1.2.1.11** Users shall be able to filter discussion threads by several tags given by post-owners while creating these dicussion threds.
        * **1.1.2.1.12** Registered users shall be able to refer to an external resource in their posts or comments by adding text annotations.
        * **1.1.2.1.13** Registered users shall be able to upvote or downvote a post or a comment.
        * **1.1.2.1.14** Registered users shall be able to report a post or comment to an admin if they think that it contains inappropriate or misleading content.
        * **1.1.2.1.15** Registered users should be able to edit their posts.
        * **1.1.2.1.16** Registered users should be able to delete their posts.
        * **1.1.2.1.17** Registered users should be able to edit their comments.
        * **1.1.2.1.18** Registered users should be able to delete their comments.

    * ### 1.1.2.2 Chat Bot (**)

        * **1.1.2.2.1** Registered users shall be able to ask a question to the chatbot at any time.
        * **1.1.2.2.2** Registered users shall be able to see previous conversations with chatbot.
        * **1.1.2.2.3** Registered users shall be able to choose a quick question from frequently asked questions provided by Chatbot.
        * **1.1.2.2.4** Registered users shall be able to answer given question with given answers by choosing one answer.
        * **1.1.2.2.5** Registered users shall be able to use chatbot to learn which tags their discomfort is under.

     * ### 1.1.2.3 Articles
        
        * **1.1.2.3.1** Doctors shall be able to create articles in _Articles_.
        * **1.1.2.3.2** Members shall be able to propose articles in _Articles_.
        * **1.1.2.3.3** Articles created by members shall need to be reviewed and approved by a doctor to be published.
        * **1.1.2.3.4** Unregistered users shall not be able to create articles in _Articles_.
        * **1.1.2.3.5** Article-owners shall add a title to their articles.
        * **1.1.2.3.6** Article-owners shall be able to edit articles they created.
        * **1.1.2.3.7** Article-owners shall be able to delete articles they created.
        * **1.1.2.3.8** Users shall be able to read articles.
        * **1.1.2.3.9** Article-owners shall add tags that describes which medical major the article they are creating is about while creating articles.

* ### 1.1.3 Notifications

   * **1.1.3.1** Registered users shall get notification after signed up.
   * **1.1.3.2** Registered users shall get notification when their posts have commented.
   * **1.1.3.3** Registered users shall get notification when other users comment a post that they commented.
   * **1.1.3.4** Registered users shall get notification when other users upvoted their comments.
   * **1.1.3.5** Registered users shall get notification when other users upvoted their articles.
   * **1.1.3.6** Registered users shall be able to modify their notification preferences.

## 1.2 System Requirements

* ### 1.2.1 Search Requirements

    * ### 1.2.1.1 Searching Mechanism

        * **1.2.1.1.1** System shall provide a searching mechanism that all users can use to search.
        * **1.2.1.1.2** System shall provide a searching mechanism that searches discussion threads and articles by categories.
        * **1.2.1.1.3** System shall provide a searching mechanism that searches discussion threads and articles by tags.
        * **1.2.1.1.4** System shall provide a searching mechanism by the names of the doctors.
        * **1.2.1.1.5** System shall provide a searching mechanism by the usernames.
        * **1.2.1.1.6** System shall provide a searching mechanism that allows searches among discussion threads in the Forum with the titles, authors, dates of the posts.
        * **1.2.1.1.7** System shall provide a searching mechanism that allows searches among articles in the _Articles_ with the titles, authors, dates of the articles.
        * **1.2.1.1.8** System shall provide a recent search history for the users.
        * **1.2.1.1.9** System shall provide a searching mechanism that allows searches among discussion threads and articles with semantic tags and keywords.
        * **1.2.1.1.10** System shall provide a searching mechanism with a given geolocation and radius.

    * ### 1.2.1.2 Sorting

        * 1.2.1.3.1 System shall provide a sorting mechanism to sort discussion threads in the Forum by the number of comments.
        * 1.2.1.3.2 System shall provide a sorting mechanism to sort discussion threads in the Forum by the number of upvotes.
        * 1.2.1.3.3 System shall provide a sorting mechanism to sort discussion threads in the Forum by the date of creation.
        * 1.2.1.3.4 System shall provide a sorting mechanism to sort discussion threads in the Forum by the date of the last comment.
        * 1.2.1.3.5 System shall provide a sorting mechanism to sort discussion threads in the Forum alphabetically in ascending or descending order.
        * 1.2.1.3.5 System shall sort comments of doctors in a discussion thread by the number of upvotes and show them at the top.
        * 1.2.1.3.6 System shall sort comments of members in a discussion thread by the date of creation of the comments and show them below the comments of doctors.
        * 1.2.1.3.7 System shall provide a sorting mechanism to sort articles in the _Articles_ by the number of upvotes.
        * 1.2.1.3.8 System shall provide a sorting mechanism to sort articles in the _Articles_ by the date of creation.
        * 1.2.1.3.9 System shall provide a sorting mechanism to sort articles in the _Articles_ alphabetically in ascending or descending order.


* ### 1.2.3 Admin Requirements

    * **1.2.3.1** Admins shall be able to log in with their usernames and passwords from the admin login page.
    * **1.2.3.2** Admins shall be able to see posts and comments reported by registered users.
    * **1.2.3.3** Admins shall be able to remove posts and comments.
    * **1.2.3.4** Admins shall be able to see reported registered users.
    * **1.2.3.5** Admins shall be able to see profiles of all users.
    * **1.2.3.6** Admins shall be able to remove registered users from the system according to their decision.
    * **1.2.3.7** Admins shall be able to ban registered users permanently or for 1-7 days according to their decision.
    * **1.2.3.8** Admins shall be able to see verification requests of doctors
    * **1.2.3.9** Admins shall be able to verify doctors.
    * **1.2.3.10** Admins should be able to see their past activities of removing, banning registered users or verifying doctors etc.
    * **1.2.3.11** Admins should get notifications for new reports and verification requests of doctors.
    * **1.2.3.12** Admins should be able to send e-mails to registered users.
    * **1.2.3.13** Admins should be able to add new admins.

* ### 1.2.4 Platforms

    * ### 1.2.4.1 Forum

        * **1.2.4.1.1** System shall highlight doctors' comments by placing them on the top in a discussion thread.
        * **1.2.4.1.2** System shall highlight post-owner's comments in a discussion thread by showing an _"Post owner"_ text on top of that comment..
        * **1.2.4.1.3** System should indicate posts edited by a registered user by showing an _"edited"_ message on top of that comment.
        * **1.2.4.1.4** System should show previous versions of a post if it is edited by a registered user.
        * **1.2.4.1.5** System should indicate coments edited by a registered user by showing an _"edited"_ message on top of that comment.
        * **1.2.4.1.6** System should keep and -show if needed- previous versions of a comment if it is edited by a registered user.
        * **1.2.4.1.7** System should indicate comments deleted by a registered user by showing a _"deleted comment"_ message in place of the deleted comment.
        * **1.2.4.1.8** System should delete all discussion-thread with its post and comments if a registered user deletes his/her post.
        * **1.2.4.1.9** System shall show number of upvotes given to a post or a comment in that post or comment.
        * **1.2.4.1.10** System should show number of downvotes given to a post or a comment in that post or comment.
        * **1.2.4.1.11** System shall provide a personalized home page to registered users including recent posts about their followed tags and categories.

    * ### 1.2.4.2 Chat Bot (**)

        * **1.2.4.2.1** Chatbot shall ask questions to the users for narrowing the possible scenarios if chatbot is not able to produce 5 or less solutions to the users’ questions.
        * **1.2.4.2.2** Chatbot shall produce a question related answer or an error message indicating that chatbot is not able to answer the question in less than 20 seconds.
        * **1.2.4.2.3** Chatbot shall give suggestions to direct users to necessary parts of the application when Chatbot provides a solution to the users.
        * **1.2.4.2.4** Chatbot shall be able to run for multiple users at the same time.
        * **1.2.4.2.5** Chatbot shall use labels to find posts and articles related to questions.
        * **1.2.4.2.6** Chatbot shall offer some suggestions after the query, including related tags to the discomfort and links to related articles and post under the given tags.

    * ### 1.2.4.3 Articles

        * **1.2.4.3.1** System shall provide an article proposal mechanism for members.
        * **1.2.4.3.2** System shall provide an article approval mechanism for articles written by members.

* ### 1.2.5 Home Page
    * **1.2.5.1** System shall provide a personalized home page to registered users including recent discussion threads and articles about their followed tags and categories.


# 2. Non-Functional Requirements

## 2.1 Availability & Accessibility

* **2.1.1** The system shall have a web application/interface, available through web browsers such as Chrome & and it shall have a native Android application, available through Android systems.  
* **2.1.2** Both interfaces shall provide the same features.  
* **2.1.3** The system language shall be English.  
* **2.1.4** The system shall support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.  

## 2.2 Security

* **2.2.1** Registered users' password shall be a minimum of 8 characters long and the password shall have at least one uppercase letter, one lowercase letter, one special character, and one numeric character.
* **2.2.2** Registeerd users shall be notified via e-mail if their password entry is unsuccessful three consecutive times.
* **2.2.3** Registered users shall be notified via e-mail if their password is changed.
* **2.2.4** System shall store hashed passwords.
* **2.2.5** System shall use HTTPS protocol.
* **2.2.6** System shall have a human verification tool (reCAPTCHA) to prevent bots.

## 2.3 Privacy

* **2.3.1** The System shall ensure that it will store personal data in accordance with the General Data Protection Regulation(GDPR) and KVKK.
* **2.3.2** The system shall always provide clear and accessible information regarding what type of data you collect (both personal data and health data) to users before they install the app.
* **2.3.3** The system shall inform the user in terms of policy and make sure that the user accepts this policy while registering to the system.
* **2.3.4** The system shall allow the user to make some information private and leave some public.

## 2.4 Performance

* **2.4.1** The system shall be capable of serving 1000 users per second/at the same time.
* **2.4.2** The system shall back-up user-expert messages once a month.
* **2.4.3** The system shall respond to each user in less than 3 seconds.
* **2.4.4** The system shall block an excessive amount of access requests made in a short amount of time.
* **2.4.5** The system should work 7/24 with no more than 2% downtime.

## 2.5 Annotations and Standards

* **2.5.1** Annotations shall be compliant with the W3C Web Annotation Data Model and follow W3C standards.
* **2.5.2** Implementation of web design and application shall obey the guidelines of [W3C Web Design and Application Standards](https://www.w3.org/standards/webdesign/).
