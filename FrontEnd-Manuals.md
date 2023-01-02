# Hippocrates FrontEnd Application
Welcome to React FrontEnd application of __Hippocrates__!

<p align="center">
  <img src="https://user-images.githubusercontent.com/61624884/210238491-edbf888f-2fa8-46a9-aef2-2c816e57f64c.png" width="500"/>
</p>

Hippocrates is a __medical experience sharing plotform__. Users can share any medical-related issues by posts, comments and read articles written by doctors.

This is the manual of the Web FrontEnd React application of the __Hippocrates__.

### Table of Contents
- #### [User Manual](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#user-manual)
    - [<p>1. Signing up</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#1-signing-up)
    - [<p>2. Logging in</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#2-logging-in)
    - [<p>3. Home Page: Browse the app</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#3-home-page-browse-the-app)
    - [<p>4. Post Page</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#4-post-page)
    - [<p>5. Article Page</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#5-article-page)
    - [<p>6. Post Creation</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#6-post-creation)
    - [<p>7. Comment Creation</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#7-comment-creation)
    - [<p>8. Article Creation</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#8-article-creation)
    - [<p>9. Article/Post/Comment Deletion</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#9-articlepost-deletion)
    - [<p>10. Categories Page and Category Following</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#10-categories-page-and-category-following)
    - [<p>11. Searching</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#11-searching)
    - [<p>12. Chatbot</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#12-frontend-chatbot)
    - [<p>13. User Profile Page and Activity History</p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#13-user-profile-page-and-activity-history)
    - [<p>14. Annotations </p>](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#14-annotations)
- #### [System Manual](https://github.com/bounswe/bounswe2022group5/wiki/FrontEnd-Manuals/#system-manual-1)


## User Manual

### 1. Signing up
- In order to signup our application from the web page, you can use the sign-up page demonstrated below. You can also access this page from anywhere on the website by clicking "Sign-Up" on navigation bar.

- While Signing-up, there are 2 types of users: One is the Members, the other one is the Doctors.

- If you are signing-up as a doctor, you also need to send us a document that proves your doctor status. Also, you need to select your branch.

- Regular users can register the system by only filling e-mail, username, password, date-of-birth fields.

- After sign-up you can use log-in page to login to the system.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210269584-d9a7f078-7593-4573-a324-4138ad0815c5.png" width="600"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210269614-c62c7fad-c7e5-467f-8d81-b3eb5787651f.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            Member Signup
        </th>
        <th>
            Doctor Signup
        </th>
    </tr>
</table>


### 2. Logging in

- To login the page after signing-up, you can directly redirect /login page, or again in anywhere of the application by clicking the "Log In" button on the navigation bar you can open the login page.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210270689-66bf6c01-bc28-4c83-8056-da4c114f0b26.png" width="800"/>
        </th>
    </tr>
    <tr>
        <th>
            Log In
        </th>
    </tr>
</table>

### 3. Home Page: Browse the app

- After Log In, our HomePage welcomes you just as in the image below.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210270891-1ea6d688-bde6-4e6f-b651-233b2d1011f1.png" width="1200"/>
        </th>
    </tr>
    <tr>
        <th>
            HomePage
        </th>
    </tr>
</table>

- By clicking the "Posts" and "Articles" buttons, you can navigate between them and see last 10 posts and articles in the homepage.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210270891-1ea6d688-bde6-4e6f-b651-233b2d1011f1.png" width="600"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210271157-ca1795df-5166-4278-9b5c-d17758651a73.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            Posts
        </th>
        <th>
            Articles
        </th>
    </tr>
</table>

- On the left side of the page, you can see several health categories. You can "Follow", "Unfollow" them or also by clicking you can filter the posts/articles by their categories.


<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210271423-60c72f57-3b1e-4c9a-8b69-34bb28bdeaf4.png" width="1200"/>
        </th>
    </tr>
    <tr>
        <th>
            Categories Followed, Anesthesiology selected
        </th>
    </tr>
</table>


- On the left side of the page again, you can see "Create Post" button. This button is visible for both Members and Doctors. But the Create Article button is only visible for Doctors.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210271604-c3348bef-4dfa-4008-b89d-0415bc4c25a4.png" width="600"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210271652-c912e89b-0e8e-422a-87d7-fc4c7e9cd71d.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            Member HomePage
        </th>
        <th>
            Doctor HomePage
        </th>
    </tr>
</table>


- On the navigation bar, you can see "Profile Page" and "Search" Fields. These are further explained in the following sections.



### 4. Post Page


- You can open up a post just by clicking onto it.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210271890-d96047e1-4f23-4858-a62d-5ee4b817b0ee.png" width="1200"/>
        </th>
    </tr>
    <tr>
        <th>
            Inside of a Post
        </th>
    </tr>
</table>

- Posts have "Create Times", "Authors", "Title", "Body" fields as you can see from the image.

- In this page, you can Upvote/Downvote a post, comment. Write a comment by adding texts and images also you can share your location.

- And if this is your post, you can see the delete button on the top of Upvote/Downvote buttons and delete your post.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210271890-d96047e1-4f23-4858-a62d-5ee4b817b0ee.png" width="600"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210272270-82e9a271-007a-4257-844c-4a12b482357d.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            Another User's Post
        </th>
        <th>
            Own Post
        </th>
    </tr>
</table>

### 5. Article Page

- Article Page structure is not far different from the Post page. 

- Note that, only Doctors can enter Article to the system and Users/Doctors can only Upvote/Downvote after the entry. There is no comment feature on the Articles.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210272539-d948a1e5-a04f-46ea-97d3-1558296b2aba.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            An Example Article Page
        </th>
    </tr>
</table>

### 6. Post Creation

- A user can create post by filling the necessary fields. "Body", "Title", "Labels (Optional)", "Location(Optional)", "Images(Optional)". Users can also select the category of the posts while creating.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210272666-9c4edf1a-4404-4736-a995-21b108db3ac3.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            Post Creation Page
        </th>
    </tr>
</table>

- You can see that there are 2 input fields as "Title" and "Body".

- On the right side of the page, Users can upload images, add labels to the post, add their current location to the post, and select the category of the post.


<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210273164-9b57ef0f-2f70-4136-bac1-8fa12c67a2db.png" width="900" height="500"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/74512010/210273120-86622c4a-7f35-4758-b1ce-ad9120ba46fa.png" width="500" height="500" />
        </th>
    </tr>
    <tr>
        <th>
            User wrote "title", "body", "selected label", "Inserted Image"
        </th>
        <th>
            Adding Label Modal
        </th>
    </tr>
</table>


### 7. Comment Creation
- To create a comment under a post, you should be a Registered user_. After logging in and entering a post page you will see the comment section under the post. You should write your comment box and click send button at the rigth side. Your comment will be seen under the comment creation part of the page and there will be a notification as "Comment is created" at the top of the page.

<img width="1172" alt="Screen Shot 2023-01-02 at 22 26 51" src="https://user-images.githubusercontent.com/81261090/210272058-d6a07877-d494-4563-9818-780b6a2b4236.png">


### 8. Article Creation
- To create an article, you should be a Doctor user. After logging in and tapping create article button at the left side of the main page, you will be directed to the article creation page. In the article creation page, you can fill the article creation form and then submit your article.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210271725-5fc59c7f-1b1f-4ae2-baa4-6858be9ae399.png" width="1400"/>
        </th>
    </tr>
    <tr>
        <th>
            Create Article Button
        </th>
    </tr>
</table>

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210271706-9a35a27a-b32d-4ebd-b64e-772b6abd98a9.png" width="1400"/>
        </th>
    </tr>
    <tr>
        <th>
            Article Creation Page
        </th>
    </tr>
</table>


### 9. Article/Post Deletion
- You can delete your articles, posts and comments if you want. When the post, article or comment is opened, there is a red bin button at right side of the component. When it is clicked, the component is deleted.

<img width="1118" alt="Screen Shot 2023-01-02 at 22 16 50" src="https://user-images.githubusercontent.com/81261090/210271286-421c8ab8-420d-4881-8c80-d891030455ce.png">



### 10. Categories Page and Category Following
- Categories part is at the right side of the main page. All the categories are listed there. You can search for a category from the search bar. Also you can follow a category if you are a registered user.

<img width="882" alt="Screen Shot 2023-01-02 at 22 13 34" src="https://user-images.githubusercontent.com/81261090/210270950-4c88efe0-4d93-4da0-a19a-a82f125f1f9b.png">


### 11. Searching
- There are two searching methods in the website. One of them is category search, user can search the category of the branch from the panel at the left side of the main page. The other is the keyword search. You can search any keyword from the searchbox at the upper side of the main page.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210270710-1a573c55-9598-4070-86bd-ffb2a901a21a.png" width="300"/>
        </th>
    </tr>
    <tr>
        <th>
            Category Search
        </th>
    </tr>
</table>

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210270729-5225470f-541d-4c4f-aa01-da5c228d7edb.png" width="1300"/>
        </th>
    </tr>
    <tr>
        <th>
            Keyword Search
        </th>
    </tr>
</table>


### 12. FrontEnd Chatbot
- Users can find the related category about their condition by using the Chatbot decision tree. They can click the options offered to communicate with the Chatbot.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210270337-fb7454c1-7416-4929-9f01-09c84ff91f3d.png" width="400"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210270342-d4635c6e-9e5a-4643-b278-fa49c357cdf6.png" width="400"/>
        </th>
    </tr>
    <tr>
        <th>
            Step 1 ChatBot
        </th>
        <th>
            Step 2 ChatBot
        </th>
    </tr>
</table>


### 13. User Profile Page and Activity History

- In the user profile page, a registered user can see their personal information and avatar/profile picture. The personal information can be edited by clicking the edit button. 
- Also, a user can see its all activity history by clicking the buttons below the personal information. While Posts, Comments, Upvoted Posts, and Upvoted Articles are available for all registered users, Articles are only for the doctor. 


<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210269873-a956748d-4789-4553-be7e-90329b980b83.png" width="1400"/>
        </th>
    </tr>
    <tr>
        <th>
            For Doctors
        </th>
    </tr>
</table>

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210269879-59462013-3d8a-4857-84e5-f197541100a3.png" width="1300"/>
        </th>
    </tr>
    <tr>
        <th>
            For Members
        </th>
    </tr>
</table>


- In the edit profile page, a user can fill the box to change their personal information by clicking the submit button. While doctors can change their hospital name, members can change their username, weight and height.

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210270128-626eed06-0c31-4f65-8e61-8a1b181cfc7b.png" width="600"/>
        </th>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210270104-f9c10e0b-9618-4f86-b2ed-66ac9b798939.png" width="600"/>
        </th>
    </tr>
    <tr>
        <th>
            For Doctors
        </th>
        <th>
            For Members
        </th>
    </tr>
</table>

### 14. Annotations

- You can make annotations on texts and images. Also you can see the annotations of the other users.

**Annotations on texts:**

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210272489-86b75d08-8c04-4015-bad7-630ea86e1f91.png" width="1300"/>
        </th>
    </tr>
    <tr>
        <th>
            Giving annotation on texts
        </th>
    </tr>
</table>

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210272490-2120c844-4888-4f83-8789-c72bc7d0936d.png" width="1300"/>
        </th>
    </tr>
    <tr>
        <th>
            Reviewing annotations of others on texts.
        </th>
    </tr>
</table>

**Annotations on images:**

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210272508-2752d3d2-b948-4d39-915c-e719d05ff441.png" width="1300"/>
        </th>
    </tr>
    <tr>
        <th>
            Giving annotation on image.
        </th>
    </tr>
</table>

<table align="center">
    <tr>
        <th>
            <img src="https://user-images.githubusercontent.com/81261090/210272510-4f55b3f9-027d-45d7-bf07-37dd1418e342.png" width="1300"/>
        </th>
    </tr>
    <tr>
        <th>
            GReviewing annotations of others on image.
        </th>
    </tr>
</table>

## System Manual

- You can easily run our React Application from a shell by using npm commands.

- This manual explains how to setup the environment for our FrontEnd app.

### If your computer does not have "npm" installed.

- If you're on a Mac, simply run the command below to install npm

`brew install node`

- If you're on a windows, Navigate to [This Site](https://nodejs.org/en/download/) and follow the steps.

### After installing npm on your computer.

1. Clone [Our Repository](https://github.com/bounswe/bounswe2022group5) to any directory on your machine.
2. Navigate to, App -> FrontEnd Directory.
3. Simply run 2 commands below and your application is ready to serve.

`npm install --force`

`npm start`

4. Now, you can reach the website from a browser on 

[http://localhost:3000](http://localhost:3000/login)


