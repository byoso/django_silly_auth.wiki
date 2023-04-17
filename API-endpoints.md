
# Endpoints

This endpoints come with the settings `"AUTO_SET": "SPA"`, or `"USE_DRF": True`.

## Prefix

By default, the DSA prefix is `auth/`, it can be set differently through `SILLY_AUTH['DSA_PREFIX'] = "elsewhere/"`. The given endpoints are coming after this prefix.

Only the Django 'classic' endpoint for "index" has no prefix.

## API endpoints

This endpoints are available if `SILLY_AUTH['AUTO_SET'] = 'SPA' (or 'SILLY')` or `SILLY_AUTH['USE_DRF'] = True.`

|Endpoint | method | form-data | Permission | Effects |
|---|---|---|---|---|
| `token/login/` | POST | credential, password | - | get an authentication token |
| `token/logout/` | GET | - | IsAuthenticated | forces delete token |
| `password/request_reset/` | POST | credential | - | sends a reset email |
| `password/change/` | POST | password, password2 | IsAuthenticated | Changes the password |
| `username/change/` | POST | username | IsAuthenticated | Changes the username |
|`email/confirm_email/resend/`| POST | credential | - | resends the confirmation email |
| `email/request_change/` | POST | email | IsAuthenticated | Sends a confirmation email for activating the new email |
| `users/my_infos/` | GET | - | IsAuthenticated | returns the user's infos |
| `users/delete_me/` | DELETE | - | IsAuthenticated | deletes the user |


### Special API endpoints

|Endpoint | method | form-data | Permission | Effects |
|---|---|---|---|---|
| `users/` | POST | username, email, password | - | Create a new user |
| `login_with_jwt/<token>/` | POST | credential, jwt_token | - | login from an email link, sets user.confirmed to True |


- 'users/' (POST) here can be disabled with `SILLY_AUTH['ALLOW_CREATE_USER_ENDPONT'] = False`, so you can replace it with a more specific one related to your application.
- login_with_jwt: this endopints will log in the user without password, this endpoint is used for passwords resets and accounts confirmations. It returns both a message and an valid auth token. By default, it is set to work with a SPA, this is why it is a POST method. This endpoint is disabled if `SILLY_AUTH['CONFIRMATION_METHOD'] = 'GET'`. Note that this endpoint requires to set `SILLY_AUTH['SPA_EMAIL_LOGIN_LINK'] = <http://your SPA page that handles the token>`, and then your SPA will have to call the endoint with POST and the token.

## `credential`
`credential` is a field that expects an email OR a username, both can match as well.

## `IsAuthenticated`
If `IsAuthenticated` is needed, add this in your headers:
- key: `Authorization`
- value: `Token {the token}`

## `jwt_token`
The token expected here is the one given in the confirmation emails links. Your SPA must get it from the link to use it.

## Route names
All the api route names in DSA follow the same convention. The route name is the same as the uri, without the DSA_PREFIX, and replacing the "/" by "_", without the trailing "/".

e.g:
|Endpoint uri| route name|
|-|-|
|`users/`|'users'|
|`token/login/`| 'token_login'|

And so on.

# 'SILLY' endpoints

The 'SILLY' choice is some sort of a development feature, but it doesn't seem to be a good idea to use it in production.

If you choose to use AUTO_SET = 'SILLY' instead of AUTO_SET = 'SPA', it will disable the `login_with_jwt` endpoint, and replace it by some classic views instead. It means that django must be configured to serve classic views properly.

