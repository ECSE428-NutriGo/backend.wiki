[Token Authentication](#token-authentication)

[Registration](#registration)

[Get User](#get-user)

[Edit User](#edit-user)

<h2 id="token-authentication">Token Authentication</h2>
The following needs to be in the header of all HTTP requests:

```javascript
{
    "Authorization": "Token <your user token>"
}
```

In order to obtain a Token, you need to log in first. This is done using the following request:

```javascript
// URL
/rest-auth/login/ (POST)

// Request
{
    "username": <user email>,
    "email": <user email>,
    "password": <user password>
}

// Response
{
    "key": <user token>, // will look something like this "490b7517f78c801f7cdbcd92beeff629d2ce7d4f"
}
```
Note: for simplicity, the username and email will both be the user's email

<h2 id="registration">Registration</h2>
To create a new user, perform the following request:

```javascript
// URL
/rest-auth/registration/ (POST)

// Request
{
    "username": <user email>,
    "password1": <user email>,
    "password2": <user email>,
    "email": <user email>
}

// Response
{
    "key": <user token>, // will look something like this "490b7517f78c801f7cdbcd92beeff629d2ce7d4f"
}
```
Note: for simplicity, the username and email will both be the user's email

<h2 id="get-user">Get User</h2>
To get a user's profile and attributes:

```javascript
// URL
/rest-auth/user/ (GET)

// Request
{}

// Response
{
    "pk": 8,
    "username": "dylan.havelock@mail.mcgill.ca",
    "email": "dylan.havelock@mail.mcgill.ca",
    "first_name": "Dylan",
    "last_name": "Havelock",
    "protein_target": "190",
    "carb_target": "300",
    "fat_target": "130"
}
```

<h2 id="edit-user">Edit User</h2>
To edit a user's attributes (e.g. target macros), perform the following request:

```javascript
// URL
/rest-auth/user/ (PUT)

// Request
{
    "username": "dylan.havelock@mail.mcgill.ca",
    "protein_target": "190",
    "carb_target": "300",
    "fat_target": "130"
}

// Response
{
    "pk": 8,
    "username": "dylan.havelock@mail.mcgill.ca",
    "email": "dylan.havelock@mail.mcgill.ca",
    "first_name": "Dylan",
    "last_name": "Havelock",
    "protein_target": "190",
    "carb_target": "300",
    "fat_target": "130"
}
```
Note: all 3 target macro fields must be present in the request