## Meeting Information 

|||
|---|---|
|Date|13/11/2022 22:00 - 23:00|
|Platform|Discord|
|Note Taker - Reviewer|Alper Canberk Balcı - Irfan Bozkurt|

## Participants 

- [X] Alper Canberk Balcı
- [X] İrfan Bozkurt 
- [ ] Mehmet Emre Akbulut 
- [ ] Oğuzhan Demirel 

## Description
- Brief meeting about the Task 13 in [Meeting 18.1](https://github.com/bounswe/bounswe2022group5/wiki/Meeting-18.1).

## Agenda

- Deciding on the table structure of the database (decided as PostgreSQL)

## Discussion
- Additional entities to the database are: Post, Comment, PostImage, CommentImage.
- We can add an ER Diagram painted by DBeaver.
<details>
    <summary>New Tables</summary>

post:

    - id (pk)
    - body
    - date
    - upvote
    - downvote
    - author (user) (fk)


comment:

    - id (pk)
    - title
    - body
    - date
    - upvote
    - downvote
    - author (user) (fk)


post_image:

    - id (pk)
    - image_url
    - post (post) (fk)


comment_image:

    - id (pk)
    - image_url
    - comment (comment) (fk)

</details>



## Next Meeting Info

|||
|---|---|
|Date|15/11/2022 15:00 - 17:00|
|Platform|LAB BM4|