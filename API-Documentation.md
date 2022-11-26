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

# Me

Validate token and return personal information of the user.

**URL** : `/auth/me/`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : IsAuthenticated

## Success Response

**Code** : `200 OK`
**Header**
```json
{
    "Authorization": "Token 944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```
**Body**


# Personal Info

Validate token and return personal information of the user.

**URL** : `/auth/me/`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : IsAuthenticated

## Success Response

**Code** : `200 OK`
**Header**
```json
{
    "Authorization": "Token 944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```
**Body**


# Logout

Remove user's token to invalidate the token

**URL** : `/auth/logout/`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : IsAuthenticated

## Success Response

**Code** : `200 OK`
**Header**
```json
{
    "Authorization": "Token 944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```
**Body**

