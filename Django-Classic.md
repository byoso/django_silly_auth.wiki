## The settings for Django classic


**settings.py** (do not care about the 'dsa_template_path' function, you will use only strings if you overload the templates)
```python
SILLY_AUTH = {

    "FULL_CLASSIC": False,  # False if you use DRF, for Django classic True gets you all out of the box.

    # FULL_CLASSIC templates, if you use FULL_CLASSIC == True, change this to your own templates
    "USE_CLASSIC_INDEX": True,  # if False, your url route must have the name='classic_index'
    "CLASSIC_INDEX": dsa_template_path("silly_auth/classic/index.html"),
    "USE_CLASSIC_ACCOUNT": True, # if False, your url route must have the name='classic_account'
    "CLASSIC_ACCOUNT": dsa_template_path("silly_auth/classic/account.html"),
    "CLASSIC_SIGNIN": dsa_template_path("silly_auth/classic/signin.html"),
    "CLASSIC_LOGIN": dsa_template_path("silly_auth/classic/login.html"),
    "CLASSIC_CHANGE_EMAIL": dsa_template_path("silly_auth/classic/change_email.html"),
    "CLASSIC_CHANGE_USERNAME": dsa_template_path("silly_auth/classic/change_username.html"),
    "CLASSIC_REQUEST_PASSWORD_RESET": dsa_template_path("silly_auth/classic/request_password_reset.html"),
    "CLASSIC_RESET_PASSWORD": dsa_template_path("silly_auth/classic/reset_password.html"),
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

### About 'dsa_template_path'

This function is not expected to be used outside of DSA, it is a simple helper that make django find the templates even if they are actually not in the expected directories, as DSA is a package, not a normal django application.

If for some reason you need to use it, you can import it :
```python
from django_silly_auth.templates.helpers import dsa_template_path
```

## Minimal testing classic project

Once DSA is installed, and your custom User created, set your project like this:

**settings.py**
```python
INSTALLED_APPS = [
    #...

    # 3rd party
    'django_silly_auth',

    # local
    "<app where your custom User is>",
]


AUTH_USER_MODEL = '<app where you custom user is>.User'

## Site's email config
EMAIL_IS_CONFIGURED = False

if EMAIL_IS_CONFIGURED:
    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
else:
    EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'

SILLY_AUTH = {
    "USE_DRF": False,
    "BASE_TEMPLATE": "silly_auth/_test/_base.html",
    "FULL_CLASSIC": True,
    "GET_ALL_USERS": True,
    "TEST_TEMPLATES": True,
}

```

+ makemigrations and migrate

Now you can see the test page in your browser at: `http://127.0.0.1:8000/auth/_test/`



