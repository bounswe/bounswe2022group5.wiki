
# Meeting 10.2   

## Meeting Information 

### Date : 08/05/2022 14:30 - 16:20
### Duration:  110 minutes
### Platform : Discord

## Participants 

- [X] Alper Canberk Balcı
- [X] Halil Burak Pala
- [X] Mehmet Emre Akbulut
- [X] Sinan Kerem Gündüz
- [X] Kardelen Demiral
- [X] Yavuz Samet Topçuoğlu
- [X] Mehmet Akif Yılmaz
- [X] Burak Mert
- [X] Engin Oğuzhan Şenol
- [X] Baver Bengin Beştaş
- [X] Oğuzhan Demirel
- [X] Buse Tolunay 


## Description

- Meeting about the Practice-app. Making last decisions.

## Agenda
- Determining endpoints of our API
- Creating an initial Django app
- Determining and implementing our models
- Division of labor
- Branching and pull request conventions
- Trying github branching and pull request system

## Discussion

- We decided not to use the endpoints we decided in our previous meeting and created a new structure for our practice-app.
- We determined our endpoints and functions together:

### Endpoints and Their HTTP Functions
|#|Endpoint|GET|POST|
|---|---|---|---|
|1|/post/api|Get all posts|Create a post|
|2|/post-info/api/&lt;_post-id_>|Get post with id _post-id_|Update the post with id post-id|
|3|/category/api|Get all categories|Create a category|
|4|/category-info/api/&lt;_category-id_>|Get posts with category with id _category-id_|Update the category with id _category-id_|
|5|/comment/api/&lt;_post-id_>|Get all comments of the post with id _post-id_|Create a comment under the post with id _post-id_|
|6|/comment-info/api/&lt;_comment-id_>|Get comment with id _comment-id_|Update the comment with id _comment-id_|
|7|/article/api|Get all articles|Create an article|
|8|/article-info/api/&lt;_article-id_>|Get article with id _article-id_|Update the article with id _article-id_|
|9|/rate-post/api/&lt;_post-id_>|Get number of upvotes and downvotes of a post with id _post-id_|Upvote or downvote a post with id _post-id_|
|10|/rate-comment/api/&lt;_comment-id_>|Get number of upvotes and downvotes of a comment with id _comment-id_|Upvote or downvote a comment with id _comment-id_|
|11|/rate-article/api/&lt;_article-id_>|Get number of upvotes and downvotes of an article with id _article-id_|Upvote or downvote an article with id _article-id_|
|12|/user/api|Get all users|Create a new user|

### Models
We have 4 models: __Category__, __Post__, __Comment__ and __Article__. We implemented these models. Here is their fields:
- __Category__
	- _name_: CharField
	- _definition_: CharField
- __Post__
	- _title_: CharField(null=false)
	- _body_: CharField(null=false)
	- _category_: ForeignKey(Category)
	- _user_: ForeignKey(User, null=false)
	- _timestamp_: DateTimeField
	- _country_: CharField
	- _covid19cases_: JSONField
	- _nof_upvotes_: IntegerField(default=0)
	- _nof_downvotes_: IntegerField(default=0)
- __Comment__
	- _body_: CharField(null=false)
	- _post_: ForeignKey(Post, null=false)
	- _user_: ForeignKey(User, null=false)
	- _timestamp_: DateTimeField
	- _city_name_: CharField
	- _weather_: CharField
	- _nof_upvotes_: IntegerField(default=0)
	- _nof_downvotes_: IntegerField(default=0)
- __Article__
	- _title_: CharField(null=false)
	- _body_: CharField(null=false)
	- _category_: ForeignKey(Category)
	- _user_: ForeignKey(User, null=false)
	- _timestamp_: DateTimeField
	- _nof_upvotes_: IntegerField(default=0)
	- _nof_downvotes_: IntegerField(default=0)

### External APIs To Be Used
We decided to use 3 external public API:
- [Meta Weather API](https://www.metaweather.com/api/): We are going to include current weather info in comments. By using the _city_name_ field of our Comment model, we are going to get weather info and put it into the _weather_ field.
- [Dictionary API](https://dictionaryapi.dev/): We are going to get definition of the name of a category by using this API.  By using _name_ field, we are going to get the definition of this word and put it in _definition_ field.
- [Coronavirus API](https://documenter.getpostman.com/view/10808728/SzS8rjbc): We are going to include number of confirmed coronavirus cases and number of deaths in a country on the day of the post sent in our posts by using this API. By using _country_ field in our posts, we are going to get number of confirmed coronavirus cases and deaths in that country and put it in _covid19cases_ field.

### Django Apps
Our django project will include these apps:
1. __user__: This app will handle /user/api endpoint. 
2. __category__: This app will handle /category/api endpoint. Category model will be in this app.
3. __category_info__: This app will handle /category-info/api/&lt;_category-id_> endpoint. 
4. __post__: This app will handle /post/api endpoint. Post model will be in this app.
5. __post_info__: This app will handle /post-info/api/&lt;_post-id_> endpoint.
6. __comment__: This app will handle /comment/api/&lt;_post-id_> endpoint. Comment model will be in this app.
7. __comment_info__: This app will handle /comment-info/api/&lt;_comment-id_> endpoint.
8. __article__: This app will handle /article/api endpoint. Article model will be in this app.
9. __article_info__: This app will handle /article-info/api/&lt;_article-id_> endpoint.
10. __rate_post__: This app will handle /rate-post/api/&lt;_post-id_> endpoint.
11. __rate_comment__: This app will handle /rate-comment/api/&lt;_comment-id_> endpoint.
12. __rate_article__: This app will handle /rate-article/api/&lt;_article-id_> endpoint.
13. ___main__: This app will be the main app. It will handle authentication and redirecting to the frontend pages of our endpoints.

### Some Notes About Implementation
- Every person will implement front-end parts of his/her own endpoint.
- There will be at least one HTML page for every end-point.
- URL structure for an app with name app-name will be like this:
	- /&lt;app-name>/&lt;optional-values> : Front End implementation
	- /&lt;app-name>/api/&lt;optional-values> : REST API implementation
- Every person will write unit-tests of the endpoint he/she will develop. 
- Every person will document his/her endpoint clearly. There will be readme files inside every app.
- Every person will write requirements about his/her endpoint. 
- A wiki page for collecting documentations about practice-app will be created.

### Branching Conventions
- There will be one issue for every branch.
- Branches will have name as:
	>practice-app/&lt;branch-type>/&lt;topic-name>-#&lt;issue number>
	
	Examples:
	> practice-app/feature/comment-info-#154
	> practice-app/bug/post-#156
- There will be 2 reviewers for every pull request and approval of at least one of them will be enough for merging.

### Other Discussion Topics
- We created initial structure of our Django app.
- We created our models.
- We tried out github branching and pull request system. We created a branch and a [pull request](https://github.com/bounswe/bounswe2022group5/pull/77) to merge it together for trial purposes.

## Action Items
|#|Task|Assignee|Reviewer|Review Deadline|Task Deadline|
|---|---|---|---|---|---|
|1|Documenting meeting notes|Halil Burak Pala|Alper Canberk Balcı|10.05.2022 20:00|09.05.2022 16:00|
|2|Creating _/user_ endpoint|Mehmet Emre Akbulut|Kardelen Demiral,Buse Tolunay|14.05.2022 20:00|14.05.2022 16:00|
|3|Writing all unit tests for _/user_ endpoint|Mehmet Emre Akbulut|Kardelen Demiral,Buse Tolunay|14.05.2022 20:00|14.05.2022 16:00|
|4|Creating _/category_ endpoint|Burak Mert|Mehmet Akif Yılmaz,Kardelen Demiral|14.05.2022 20:00|14.05.2022 16:00|
|5|Writing all unit tests for  _/category_ endpoint|Burak Mert|Mehmet Akif Yılmaz,Kardelen Demiral|14.05.2022 20:00|14.05.2022 16:00|
|6|Creating _/category-info_ endpoint|Buse Tolunay|Burak Mert, Halil Burak Pala|14.05.2022 20:00|14.05.2022 16:00|
|7|Writing all unit tests for  _/category-info_ endpoint|Buse Tolunay|Burak Mert, Halil Burak Pala|14.05.2022 20:00|14.05.2022 16:00|
|8|Creating _/post_ endpoint|Yavuz Samet Topçuoğlu|Mehmet Emre Akbulut, Alper Canberk Balcı|14.05.2022 20:00|14.05.2022 16:00|
|9|Writing all unit tests for  _/post_ endpoint|Yavuz Samet Topçuoğlu|Mehmet Emre Akbulut,Alper Canberk Balcı|14.05.2022 20:00|14.05.2022 16:00|
|10|Creating _/post-info_ endpoint|Kardelen Demiral|Yavuz Samet Topçuğlu, Sinan Kerem Gündüz| 14.05.2022 20:00| 14.05.2022 16:00 |
|11|Writing all unit tests for  _/post-info_ endpoint|Kardelen Demiral|Yavuz Samet Topçuoğlu, Sinan Kerem Gündüz|14.05.2022 20:00|14.05.2022 16:00|
|12|Creating _/comment_ endpoint|Halil Burak Pala|Burak Mert, Sinan Kerem Gündüz|14.05.2022 20:00|14.05.2022 16:00|
|13|Writing all unit tests for  _/comment_ endpoint|Halil Burak Pala|Sinan Kerem Gündüz, Burak Mert|14.05.2022 20:00|14.05.2022 16:00|
|14|Creating _/comment-info_ endpoint|Sinan Kerem Gündüz|Halil Burak Pala, Oğuzhan Demirel|14.05.2022 20:00|14.05.2022 16:00|
|15|Writing all unit tests for  _/comment-info_ endpoint |Sinan Kerem Gündüz|Halil Burak Pala, Oğuzhan Demirel |14.05.2022 20:00|14.05.2022 16:00|
|16|Creating _/article_ endpoint|Alper Canberk Balcı|Mehmet Akif Yılmaz, Baver Bengin Beştaş|14.05.2022 20:00|14.05.2022 16:00|
|17|Writing all unit tests for  _/article_ endpoint|Alper Canberk Balcı|Mehmet Akif Yılmaz, Baver Bengin Beştaş|14.05.2022 20:00|14.05.2022 16:00|
|18|Creating _/article-info_ endpoint|Mehmet Akif Yılmaz|Alper Canberk Balcı, Oğuzhan Demirel|14.05.2022 20:00|14.05.2022 16:00|
|19|Writing all unit tests for  _/article-info_ endpoint|Mehmet Akif Yılmaz|Alper Canberk Balcı, Oğuzhan Demirel|14.05.2022 20:00|14.05.2022 16:00|
|20|Creating _/rate-post_ endpoint|Oğuzhan Demirel|Mehmet Emre Akbulut,Engin Oğuzhan Şenol|14.05.2022 20:00|14.05.2022 16:00|
|21|Writing all unit tests for  _/rate-post_ endpoint|Oğuzhan Demirel|Mehmet Emre Akbulut, Engin Oğuzhan Şenol|14.05.2022 20:00|14.05.2022 16:00|
|22|Creating _/rate-comment_ endpoint|Engin Oğuzhan Şenol|Baver Bengin Beştaş, Yavuz Samet Topçuoğlu|14.05.2022 20:00|14.05.2022 16:00|
|23|Writing all unit tests for  _/rate-comment_ endpoint|Engin Oğuzhan Şenol|Baver Bengin Beştaş, Yavuz Samet Topçuoğlu|14.05.2022 20:00|14.05.2022 16:00|
|24|Creating _/rate-article_ endpoint|Baver Bengin Beştaş|Engin Oğuzhan Şenol,Buse Tolunay|14.05.2022 20:00|14.05.2022 16:00|
|25|Writing all unit tests for  _/rate-article_ endpoint|Baver Bengin Beştaş|Engin Oğuzhan Şenol,Buse Tolunay|14.05.2022 20:00|14.05.2022 16:00|
|26|Creating a main app which handles authentication and creates a user interface for reaching endpoints|Halil Burak Pala|Mehmet Emre Akbulut|15.05.2022 20:00|15.05.2022 16:00|
|27|Creating new labels for issues related to practice-app. |Alper Canberk Balcı|Halil Burak Pala|13.05.2022 20:00|12.05.2022 20:00|
