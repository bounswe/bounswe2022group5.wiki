
# Mobile Meeting 4

## Meeting Information 

|||
|---|---|
|Date|13/11/2022 13:00 - 13:45|
|Platform|Discord|
|Note Taker - Reviewer|Halil Burak Pala - Engin Oğuzhan Şenol|

## Participants 

- [X] Baver Bengin Beştaş
- [X] Engin Oğuzhan Şenol
- [X] Halil Burak Pala 
- [X] Kardelen Demiral

## Description
- Fourth meeting of the Mobile Team in which we discuss how to proceed after Milestone 1.

## Agenda
- Reviewing [Meeting 17.1](https://github.com/bounswe/bounswe2022group5/wiki/Meeting-17.1)
- Discussing new mobile pages that we are going to create
- Work distribution

## Discussion
- We reviewed what we discussed in [Meeting 17.1](https://github.com/bounswe/bounswe2022group5/wiki/Meeting-17.1).
- We took a look at what other teams have done.
- We discussed which models do we need in the medium term and how they should be structured. These are the models and their fields we came up with:
	- __Post__: id, title, body, date, location, author, images, comments, upvote number, downvote number, commentedbydoctor
	- __Comment__: id, postid, body, date, author, upvote number, downvote number
	- __Article__: id, title, body, date, author, images, upvote number, downvote number
	- Other models and fields will be created after discussing with other teams.
- We discussed which pages should we create in the medium term. These are the pages that we came up with:
	- Post creation page
	- Post page in which post body and comments can be read
	- Articles page in which all articles can be seen
	- Article creation page
	- Article page in which an article can be read
	- Pages that can be reached from the profile page:
		- Upvotes page
		- Comments page
		- Posts page
	- Edit profile page
	- An inital search page (if time permits)
- Bottom bar should be reachable in all app. For the time being, it is only accessible in home page (forum and articles page).
- Personal Data Protection Law (KVKK) form and document upload feature should be added to the sign up page.

## Action Items 

|#|Task|Assignee|Task Deadline|Reviewer|Review Deadline|
|---|---|---|---|---|---|
|1|Updating existing models and creating new models. Adding mock data|Halil|15.11.2022 23:59|Kardelen|16.11.2022 12:00|
|2|Adding KVKK form and document upload feature to the signup page|Kardelen|18.11.2022 23:59|Halil|19.11.2022 12:00|
|3|Creating a post creation page|Kardelen|18.11.2022 23:59|Halil|19.11.2022 12:00|
|4|Creating an article creation page|Kardelen|18.11.2022 23:59|Halil|19.11.2022 12:00|
|5|Creating a post reading page|Bengin|18.11.2022 23:59|Oğuzhan|19.11.2022 12:00|
|6|Creating an article reading page|Bengin|18.11.2022 23:59|Oğuzhan|19.11.2022 12:00|
|7|Updating profile page|Oğuzhan|18.11.2022 23:59|Bengin|19.11.2022 12:00|
|8|Creating sub-profile pages|Oğuzhan|18.11.2022 23:59|Bengin|19.11.2022 12:00|
|9|Making bottom bar reachable throughout all app|Halil|18.11.2022 23:59|Kardelen|19.11.2022 12:00|

## Additional Notes
- We are dependent on backend implementation to finalize the model and page implementations
- If time does not permit, search, notifications and settings pages will be implemented in the following weeks.
- We need to discuss the following with other teams (especially with the backend team):
	- Which fields will the User model have in its final form?
	- How will category and tag models be implemented? How can we use them at this stage of the app?
	- How will location info be managed?

## Next Meeting Info

|||
|---|---|
|Date|19/11/2022 13:00 - 14:00|
|Platform|Discord|
