#### Hippocrates

# Sign Up

Signup user with credentials that are needed to create a user.

**URL** : `/auth/register/`

**Method** : `POST`

**Auth required** : NO

**Permissions required** : None

## Success Response

**Code** : `200 OK`

**Body**

User Types:
```json
{
    "ADMIN": 0
    "DOCTOR": 1,
    "MEMBER": 2,
}
```
For User:
```json
{
    "email": joe.doe@gmail.com,
    "password": joedoepassword,
    "type": 2,
}
```

## Notes

* Initially, the default signup endpoint handles the fields of the Abstract Base User class.

# Login

Log user in with credentials that are needed for a user to login.

**URL** : `/auth/login/`

**Method** : `POST`

**Auth required** : NO

**Permissions required** : None

## Success Response

**Code** : `200 OK`

**Body**

User Types:
```json
{
    "ADMIN": 0
    "DOCTOR": 1,
    "MEMBER": 2,
}
```
For User:
```json
{
    "email": joedoe@gmail.com,
    "password": joedoepassword,
    "type": 2,
}
```
For Token:
```json
{
    "data": {
             "email":joedoe@gmail.com,
             "password: joedowpassword
             }
    "token": 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
}
```



## Notes

* Initially, the default signup endpoint handles the fields of the Abstract Base User class.
* If the user is a Doctor (type: 1), they can only use their e-mail address to login.
* If the user is a Member (type: 2), they can either use their e-mail address or their username to login. It is checked later which is used.
# Me

Validate token and return personal information of the user.

**URL** : `/auth/me/`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : IsAuthenticated

**Header**
```json
{
    "Authorization": "Token 944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```
**Body**

## Success Response

**Code** : `200 OK`



# Logout

Remove user's token to invalidate the token

**URL** : `/auth/logout/`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : IsAuthenticated

**Header**
```json
{
    "Authorization": "Token 944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```
**Body**

## Success Response

**Code** : `200 OK`


# Get all Posts

This endpoint gives all the posts using pagination.

**URL** : `/forum/posts`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : IsAuthenticated

**Header**
```json
{
    "Authorization": "Token 944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```

**Query**
```
    ?page=int
```
**Body**


## Success Response

```json
    "items":{
             "title" : "Test Title"
             "author" = "Test Author"
             "body" = "Test Body"
             "date" = DateFormat
             "upvote" = 3
             "downvote" = 2
     }
     
```

**Code** : `200 OK`

