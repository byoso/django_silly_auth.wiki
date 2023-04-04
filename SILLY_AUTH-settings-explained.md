# settings

Let's go more in depth into the settings `SILLY_AUTH` in the **settings.py**. First, it is optionnal, if you want to use DSA with its 'out-of-the-box' settings, just don't include this in your **settings.py**

(do not care the 'dsa_template_path' function, use strings instead if you overload the concerned settings)

```python

SILLY_AUTH_SETTINGS = {
    # General settings
    "SITE_NAME": None,  # str used in templates if provided
    "SITE_URL": None,  # http:// entry url ('index') used in templates if provided
    "USE_DRF": True,  # False for only classic django views
    "USE_ALL_TEMPLATES": False,  # False recommended if you use DRF, otherwise True is good to go fast.
    "BASE_TEMPLATE": dsa_template_path("silly_auth/_base.html"),  # if you use the provided templates

    "GET_ALL_USERS": False,  # True for dev tests only, opens the endpoint
    "PRINT_WARNINGS": True,  # print warnings to terminal

    # emails settings
    "EMAIL_TERMINAL_PRINT": True,  # print emails to terminal
    "EMAIL_VALID_TIME": 600,  # seconds

    # login / logout (DRF views)
    "ALLOW_LOGIN_ENDPOINT": True,  # activate this endpoint
    "LOGIN_REDIRECT": None,  # set an endpoint to redirect to after successfull login
    "ALLOW_LOGOUT_ENDPOINT": True,  # activate this endpoint

    # account creation (DRF views)
    "ALLOW_CREATE_USER_ENDPOINT": True,  # activate this endpoint
    "ALLOW_EMAIL_CONFIRM_ENDPOINT": True,  # activate this 'GET' endpoint (hook for email link)
    "EMAIL_SEND_ACCOUNT_CONFIRM_LINK": True,
    "ACCOUNT_CONFIRMED_REDIRECT": None,
    "EMAIL_CONFIRM_ACCOUNT_TEMPLATE":
        dsa_template_path("silly_auth/emails/confirm_email.txt"),

    # password reset (forgotten password, contains classic views, accepts GET from email link)
    "ALLOW_RESET_PASSWORD_ENDPOINT": True,  # activate this endpoint
    "EMAIL_SEND_PASSWORD_RESET_LINK": True,
    "EMAIL_RESET_PASSWORD_TEMPLATE":
        dsa_template_path("silly_auth/emails/request_password_reset.txt"),
    #   default frontend are classic django views, you can change it to
    #   your own views and/or templates
    "RESET_PASSWORD_ENDPOINT": "auth/password/reset/",
    "RESET_PASSWORD_TEMPLATE": dsa_template_path("silly_auth/reset_password.html"),
    "RESET_PASSWORD_DONE_TEMPLATE": dsa_template_path("silly_auth/reset_password_done.html"),

    # password change (DRF view)
    "ALLOW_CHANGE_PASSWORD_ENDPOINT": True,  # activate this endpoint

    # email change (DRF view)
    "ALLOW_CHANGE_EMAIL_ENDPOINT": True,  # activate this endpoint
    "EMAIL_SEND_NEW_EMAIL_CONFIRM_LINK": True,

    "ALLOW_CONFIRM_NEW_EMAIL_HOOK_ENDPOINT": True,  # activate this 'GET' endpoint (hook for email link)
    # if Flase, change this:
    "CONFIRM_NEW_EMAIL_HOOK_ENDPOINT": "confirm_new_email/<token>/",  # default is a classic view
    "NEW_EMAIL_CONFIRM_TEMPLATE": dsa_template_path("silly_auth/new_email_confirm.html"),  # if new email hook activated
    "NEW_EMAIL_CONFIRMED_DONE_TEMPLATE": dsa_template_path("silly_auth/new_email_confirmed_done.html"),  # if new email hook activated

    # for DSA dev,
    "TEST_TEMPLATES": False,  # for dev,  opens 2 "_test/" endpoints

}
```