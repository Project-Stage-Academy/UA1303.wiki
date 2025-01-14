## Set Up

Current version of FORUM app supports Google and Github social authentication.

1) **Get google and github OAuth `clientID` and `SecretKey`.** Or generate you own.
Add social auth keys to your `.env` file for the backend.

```
GOOGLE_OAUTH_CLIENT_ID =
GOOGLE_OAUTH_CLIENT_SECRET =

GITHUB_OAUTH_CLIENT_ID =
GITHUB_OAUTH_CLIENT_SECRET =
```

Add social clientID keys for your react app in `frontend/.env` file

```
REACT_APP_GOOGLE_CLIENT_ID=
REACT_APP_GITHUB_CLIENT_ID=
```

2) **Start your application** and go to 127.0.0.1:8000/admin in browser

3) **Use your credentials to login** OR create a superuser (optional)

4) **Find "Applications"** under "DJANGO OAUTH TOOLKIT" section and hit "+Add" button
<img width="960" alt="Screenshot 2025-01-12 at 23 28 22" src="https://github.com/user-attachments/assets/1928d66a-265e-470c-b1ef-4941aec69d14" />


5) **Make configuration for you application** :
> [!CAUTION]
> DO NOT SAVE APPLICATION AT THIS POINT.

```
Client id: do not change
User: 1
Redirect uris: leave blank
Post logout redirect uris: leave blank
Client type: Public
Authorization grant type: Resource owner password-based
Client secret: do not change
Has client secret: remove checkbox
Name: add any name (optional)
```

6) **COPY Client id BEFORE saving the application.** And set env variable for frontend in `frontend/.env` file

```
REACT_APP_SOCIALAUTH_CLIENT_ID= <your generated client id>
```

7) **Save the application now.**

Configuration is done. Now you can do social login from your frontend.

## How it works
![Screenshot 2025-01-13 at 23 38 15](https://github.com/user-attachments/assets/8d6b1dd1-6b02-4587-8709-0e9e8d402f6f)

![Screenshot 2025-01-13 at 23 52 54](https://github.com/user-attachments/assets/2ccf6116-aad6-4418-b8f8-e8074efa5255)


