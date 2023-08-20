# SILLY_AUTH generalities
All the settings of DSA are done in your settings.SILLY_AUTH variable, every time it is said configure "FOO = BAR" means that:

**settings.py**
```python
SILLY_AUTH = {
    "FOO": BAR,
}
```

# AUTO_SET

The best way to start is to use AUTO_SET:

**settings.py**
```python
SILLY_AUTH = {
    "AUTO_SET": "API",  # actually, only "CLASSIC" or "API" are used in a real project
}
```
Whatever is your choice, if you set both AUTO_SET and additional settings,the additional settings will override the ones set by the AUTO_SET.

`AUTO_SET` can take 4 values:

## "TRY":  
Default setting, just run your server and play with it to see what it can do with classic vues.

## "CLASSIC":  
Good for production, you'll have to set up a few more things:
- `CLASSIC_INDEX` = <your actual index template>, eg: "a_django_template_path/index.html"
- `CLASSIC_ACCOUNT` = <your account index template>, if you don't have one, set the same as your index.
- `TEMPLATES_TITLE` = "D.S. AUTH",  # title for the provided templates
- `BASE_TEMPLATE` = "silly_auth/_base.html",  # change this to your own base template, note that you can copy and overload to your taste the one from `django_silly_auth/templates/silly_auth/_try/_base.html` to start quickly. 

## "API":
Use this one if you are building a SPA, DSA will not use classic views at all, but endpoints instead. Set this:
- `API_EMAIL_LOGIN_LINK` = "http://my_domain.com/my_endpoint/",  # + <jwt_token>" 
The address of your SPA's endpoint that will receive GET requests with a token from confirmations emails. This jwt token will be used to login without password, only from an email confirmed connection.

**A short example:**
```
# If you set:
SILLY_AUTH = {
    "AUTO_SET": "API",
    "API_EMAIL_LOGIN_LINK": "http://my_domain.com/my_endpoint/",
    #...
}
```
When a user clicks the email confirmation link, he sends a GET request like that:
```sh
GET http://my_domain.com/my_endpoint/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjgwNz...(and more)
```

## "SILLY"
Hybrid monster between classic and spa, it will use drf, but the confirmation links in the emails will lead to classic views, it can be an option while in development before switching to "SPA".
- `SILLY_LINK_TO_API` = "http://your spa address", the link will be included in the confirmations templates to redirect the user to your SPA.

## "TEST"
For DSA development, opens all the urls to perform the tests.

## In all cases
You should add this:
- `SITE_NAME` = "The Name of the site", that will be used in the emails and some classic views.


# settings in detail

The AUTO_SET is the best way, once it is set, the specified options will override the ones normally taken by the AUTO_SET, choose wisely. The values here are the default ones.

**settings.py**
```python

SILLY_AUTH = {
    # Quick settings
    "AUTO_SET": 'CLASSIC',  # 'CLASSIC', 'API', 'TRY', 'SILLY' or 'TEST'
    "DSA_PREFIX": 'auth/',  # only the CLASSIC_INDEX view has a blank prefix, it's the entry point in a classic site.

    # Secondary settings
    "SITE_NAME": None,  # str used in templates if provided
    "DELETE_UNCONFIRMED_TIME": 24.0,  # hours after what an unconfirmed account is deleted, O to set off
    "ALLOW_CHANGE_USERNAME": True,  # allows the change username endpoint


    # Classic settings
    "USE_CLASSIC": True,
        # redirections
    "USE_CLASSIC_INDEX": True,  # if False, your index route must have the name='classic_index' or change CLASSIC_INDEX_NAME
    "USE_CLASSIC_ACCOUNT": True,  # if False, your account route must have the name='classic_account'
        # templates settings
    "TEMPLATES_TITLE": "D.S. AUTH",  # title if you use the provided templates
    "BASE_TEMPLATE": "silly_auth/_base.html",  # if you use the provided templates
        # routes names
    "CLASSIC_INDEX_NAME": 'classic_index',  # name of the classic_index route
        # templates paths
    "CLASSIC_INDEX": "silly_auth/classic/index.html",
    "CLASSIC_ACCOUNT": "silly_auth/classic/account.html",
    "CLASSIC_SIGNUP": "silly_auth/classic/signup.html",
    "CLASSIC_LOGIN": "silly_auth/classic/login.html",
    "CLASSIC_CHANGE_EMAIL": "silly_auth/classic/change_email.html",
    "CLASSIC_CHANGE_USERNAME": "silly_auth/classic/change_username.html",
    "CLASSIC_REQUEST_PASSWORD_RESET": "silly_auth/classic/request_password_reset.html",
    "CLASSIC_RESET_PASSWORD": "silly_auth/classic/reset_password.html",
    "CLASSIC_REQUEST_RESEND_ACCOUNT_CONFIRMATION_EMAIL": "silly_auth/classic/request_resend_account_confirmation_email.html",

    # DRF settings
    "USE_DRF": False,  # False for only classic django views
    "CONFIRMATION_METHOD": 'GET',  # 'GET' or 'POST'
    "ALLOW_CREATE_USER_ENDPOINT": True,  # activate this endpoint
    "ALLOW_MY_INFOS_ENDPOINT": True,  # activate this endpoint
    "ALLOW_DELETE_ME_ENDPOINT": True,  # activate this endpoint
    "USER_INFOS_EXCLUDE": ['password', 'id'],  # fields to exclude from the user infos

    # pure API only:
    "API_EMAIL_LOGIN_LINK": "http://your spa address/",  # + <jwt_token>",


    # Silly settings
    "USE_SILLY": False,
    "SILLY_LINK_TO_API": None,  # link used in templates to get back to your SPA

    # emails settings
    "EMAIL_TERMINAL_PRINT": True,  # print emails to terminal
    "EMAIL_VALID_TIME": 1200,  # seconds
    "EMAIL_CONFIRM_ACCOUNT_TEMPLATE":
        "silly_auth/emails/confirm_email.txt",
    "EMAIL_RESET_PASSWORD_TEMPLATE":  # email template
        "silly_auth/emails/request_password_reset.txt",

    # For development,
    "TRY_TEMPLATES": False,  # for dev only,  opens 2 "_test/" endpoint
    "VERBOSE": False,  # prints to terminal : imports
    "ALLOW_GET_ALL_USERS": False,  # for DEV ONLY,  opens 'users/all/' endpoint
}

```
# AUTO_SET in detail

```python

match auto_set:
    case "CLASSIC":
        SILLY_AUTH_SETTINGS["USE_DRF"] = False
        SILLY_AUTH_SETTINGS["USE_CLASSIC"] = True
        SILLY_AUTH_SETTINGS["CONFIRMATION_METHOD"] = 'GET'

    case "API":
        SILLY_AUTH_SETTINGS["USE_DRF"] = True
        SILLY_AUTH_SETTINGS["USE_CLASSIC"] = False
        SILLY_AUTH_SETTINGS["CONFIRMATION_METHOD"] = 'POST'

    case "SILLY":
        SILLY_AUTH_SETTINGS["USE_DRF"] = True
        SILLY_AUTH_SETTINGS["USE_CLASSIC"] = False
        SILLY_AUTH_SETTINGS["CONFIRMATION_METHOD"] = 'GET'
        SILLY_AUTH_SETTINGS["USE_SILLY"] = True

    case "TRY":
        SILLY_AUTH_SETTINGS["USE_DRF"] = False
        SILLY_AUTH_SETTINGS["USE_CLASSIC"] = True
        SILLY_AUTH_SETTINGS["CONFIRMATION_METHOD"] = 'GET'
        SILLY_AUTH_SETTINGS["BASE_TEMPLATE"] = "silly_auth/_try/_base.html"
        SILLY_AUTH_SETTINGS["TRY_TEMPLATES"] = True
        SILLY_AUTH_SETTINGS["VERBOSE"] = True

    case "TEST":
        SILLY_AUTH_SETTINGS["USE_DRF"] = True
        SILLY_AUTH_SETTINGS["ALLOW_CREATE_USER_ENDPOINT"] = True,
        SILLY_AUTH_SETTINGS["ALLOW_MY_INFOS_ENDPOINT"] = True,
        SILLY_AUTH_SETTINGS["ALLOW_DELETE_ME_ENDPOINT"] = True,
        SILLY_AUTH_SETTINGS["USE_CLASSIC"] = True
        SILLY_AUTH_SETTINGS["USE_CLASSIC_INDEX"] = True,
        SILLY_AUTH_SETTINGS["USE_CLASSIC_ACCOUNT"] = True,
        SILLY_AUTH_SETTINGS["USE_SILLY"] = True
        SILLY_AUTH_SETTINGS["CONFIRMATION_METHOD"] = 'GET'
        SILLY_AUTH_SETTINGS["BASE_TEMPLATE"] = "silly_auth/_try/_base.html"
        SILLY_AUTH_SETTINGS["EMAIL_TERMINAL_PRINT"] = False
```


