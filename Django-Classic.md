## The settings for Django classic


**settings.py**
```python
SILLY_AUTH = {

       # FULL_CLASSIC templates, if you use FULL_CLASSIC == True, change this to your own templates
    "USE_CLASSIC_INDEX": True,  # if False, your url route must have the name='classic_index'
    "CLASSIC_INDEX": "silly_auth/classic/index.html",
    "USE_CLASSIC_ACCOUNT": True,  # if False, your url route must have the name='classic_account'
    "CLASSIC_ACCOUNT": "silly_auth/classic/account.html",
    "CLASSIC_SIGNUP": "silly_auth/classic/signup.html",
    "CLASSIC_LOGIN": "silly_auth/classic/login.html",
    "CLASSIC_CHANGE_EMAIL": "silly_auth/classic/change_email.html",
    "CLASSIC_CHANGE_USERNAME": "silly_auth/classic/change_username.html",
    "CLASSIC_REQUEST_PASSWORD_RESET": "silly_auth/classic/request_password_reset.html",
    "CLASSIC_RESET_PASSWORD": "silly_auth/classic/reset_password.html",
    "CLASSIC_REQUEST_RESEND_ACCOUNT_CONFIRMATION_EMAIL": "silly_auth/classic/request_resend_account_confirmation_email.html",

}
```

## FULL_CLASSIC

Set on True, this will give you access to all the 'classic' django views and templates, you should not use it together with 'USE_DRF = True', choose your side, api or classic.

You will then be able to refine your choice with the other 'CLASSIC_' settings.


## Overload CLASSIC_INDEX and CLASSIC_ACCOUNT templates
### Overload the templates
Even if you keep USE_CLASSIC_INDEX and USE_CLASSIC_ACCOUNT True, you absolutely must change the templates to your own ones in CLASSIC_INDEX and CLASSIC_ACCOUNT, the provided ones are too generic to be used, the index is the first page of your project, it deserves some attention.


### Overload the views properly
Set USE_CLASSIC_INDEX / ACCOUNT to False, make your own views, but **be sure to route the url with the names `classic_index` or `classic_account`**, otherwise the redirections with the rest of DSA will not work.

e.g your **urls.py**
```python
urlpatterns = [
    path('your/path_to_index/', your.views.your_index, name='classic_index'),
    path('your/path_to_account/', your.views.your_account, name='classic_account'),
]
# the names must remain "classic_index" and "classic_account"
```

## Overload a template
It is quite easy, just add the wanted parameter in you settings.SILLY_AUTH dictionary, and set your template path in the usual django way.
e.g:
```python
SILLY_AUTH = {
    # ...
    CLASSIC_INDEX = "my_project/index.html",
    CLASSIC_ACCOUNT = "my_project/account.html"
}
```


