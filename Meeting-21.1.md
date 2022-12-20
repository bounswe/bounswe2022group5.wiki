# Meeting 21.1

## Meeting Information 

|||
|---|---|
|Date|29/11/2022 15:10 - 17:00|
|Platform|Cmpe Building, BM4, Lab Session|
|Note Taker - Reviewer| Alper Canberk Balcı - Mehmet Emre Akbulut|

## Participants 

- [X] Alper Canberk Balcı
- [ ] Baver Bengin Beştaş 
- [X] Burak Mert 
- [X] Engin Oğuzhan Şenol 
- [X] Halil Burak Pala 
- [ ] İrfan Bozkurt 
- [X] Kardelen Demiral 
- [X] Mehmet Emre Akbulut 
- [X] Oğuzhan Demirel 
- [X] Ozan Kılıç
- [X] Sinan Kerem Gündüz
- [X] Yavuz Samet Topçuoğlu

## Description

- Weekly routine meeting held on Tuesday in the LAB.
- The eighth meeting of the semester. 

## Agenda
(List of topics that will be discussed in the meeting)  
  
A. Reporting each task performed by each team last week. A quick review and information/catching up session. These talking points should be written by the team member that will talk about that task, *before the meeting*.  
1. Backend:  
  1.1 Upvote/Downvote Comments, Posts, Articles. Related endpoints.  
  1.2 Little additions like new fields to old tables.  
  1.3 New deployment.  
  1.4 What to implement this week, discussed with other teams.
2. Mobile:  
  2.1 Post create, article create pages are ready, however not connected via buttons.  
  2.2 Profil page, and what will be in there: medical history, sign-up date, date of birth, Category/Branch of the Doctor, Full name/username, mail address?, avatar. For the Doctor-Member differentiation Backend give value indicating Null, and Frontend/Mobile will handle it.    
  2.3 Will connect pages and do API connection.  
3. Frontend  
  3.1 Geolocation implemented in create post, comment (use my location). what to improve: a button for new tab opening google maps.   
  3.2 What does longitude latitude returns? string or float? check! what to return when null?: dont add those fields to request, backend will check, if null etc.   
  3.3 Post, Comment create pages, adding images, voting are implemented.   
  3.4 Profile page initialized, it is discussed with backend.   

## Discussion
(List of discussion items talked about in the meeting, among the members, with customer, or T.A. Put emphasis on key aspects by using markdown, please.)  

1. What to show to Members who opened a Doctor's profile page: Posts, Articles posted by the Doctor. Branch/Category, hospital name, full name of the Doctor.  
2. New API: get all articles by author. For the *discussion 1*.
3. Adding categories to DB for Milestone 2 presentation purposes, static.  
4. Check doctor if they are verified to login the page.  
5. Category onthology addition. backend ont desing. Do it or not before Milestone 2.
6. Search functionality may be implemented by mobile if backend will finish it to a certain degree: Word filtering in title and body.  
7. Pagination mobile not implemented yet.  
8. What to do until Milestone 2: search, onthology for tags, categories, annotation. To a certain degree, some are going to be mock pages, our time is restricted.  
9. Requirements page will be updated before final milestone to eliminate some unnecessary and not implemented functionalities.  
10. On monday, a practice presentation to TA.  
## Additional Notes

- Note 1:
  - Milestone1 grades will be uploaded to Moodle soon.


## Action Items 

|#| Task | Assignee | Task Deadline | Reviewer | Review Deadline |
|---|---|---|---|---|---|
|1| [Backend] Developing Personal Info API. [Issue #316](https://github.com/bounswe/bounswe2022group5/issues/316)| Alper Canberk Balcı | 03/12/2022 20:00 | Mehmet Emre Akbulut | 03/12/2022 23:00 |
|2| [Milestone Presentation] Preparing scenarios that are covering the new functionalities for the Milestone 2. | Alper Canberk Balcı, Front, Mobile | 04/12/2022 21:00 | Halil Burak Pala | 05/12/2022 12:00 |
|3| [Frontend] Implement Create-Article Page | Sinan Kerem Gündüz | 04/12/2022 21:00 | Frontend | 05/12/2022 12:00 |
|4| [Frontend] Add necessary create and redirect buttons in homepage and navbar  | Sinan Kerem Gündüz | 04/12/2022 21:00 | Frontend | 05/12/2022 12:00 |
|5| [Frontend] Adding functionalities to the Profile Page | Yavuz Samet Topcuoglu | 04/12/2022 21:00 | Burak Mert | 05/12/2022 12:00 |
|6| [Frontend] Display Post and Articles that are fetched from backend  | Yavuz Samet Topcuoglu | 04/12/2022 21:00 | Sinan Kerem Gündüz | 05/12/2022 12:00 |
|7| [Mobile] Fixing bugs in the post/article reading pages | Baver Bengin Bestas | 04/12/2022 21:00 | Sinan Kerem Gündüz | 05/12/2022 12:00 |
|8| [Mobile] API functions in the home page | Halil Burak Pala | 04/12/2022 21:00 | Sinan Kerem Gündüz | 05/12/2022 12:00 |
|9| [Mobile] API functions in the post/article reading pages | Kardelen Demiral | 04/12/2022 21:00 | Sinan Kerem Gündüz | 05/12/2022 12:00 |
|10| [Mobile] Profile page improvements | Engin Oguzhan Senol| 04/12/2022 21:00 | Sinan Kerem Gündüz | 05/12/2022 12:00 |
## Next Meeting Info

|||
|---|---|
|Date|05/12/2022 17:00 - 18:00 (Hour tentative)|
|Platform|Discord - Presentation Practice|