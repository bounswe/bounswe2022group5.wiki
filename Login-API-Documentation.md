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
    "username": joedoeusername,
    "password": joedoepassword,
    "type": 2,
}
```
For Token:
```json
{
    "token": eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImpvZWRvZXVzZXJuYW1lIiwicGFzc3dvcmQiOiJqb2Vkb2VwYXNzd29yZCIsInR5cGUiOjJ9.ZNbFvCh8N6CwR50TdVc5ciJgpyeq8OuFiZDf58VkzT4
}
```



## Notes

* Initially, the default signup endpoint handles the fields of the Abstract Base User class.
* If the user is a Doctor (type: 1), they can only use their e-mail address to login.
* If the user is a Member (type: 2), they can either use their e-mail address or their username to login. It is checked later which is used.
* For Token, check: https://jwt.io/#debugger-io?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImpvZWRvZXVzZXJuYW1lIiwicGFzc3dvcmQiOiJqb2Vkb2VwYXNzd29yZCIsInR5cGUiOjJ9.ZNbFvCh8N6CwR50TdVc5ciJgpyeq8OuFiZDf58VkzT4