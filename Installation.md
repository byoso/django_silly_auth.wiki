
## 01 Install the package

```sh
pip install django-silly-auth
```

## 02 Add the mixin to your user model

Note that you need to have a custom user model created somewhere. The mixin is before the AbstractUser if you use one.

**users/models.py** (or wherever is your custom user model)
```python
from dango_silly_auth.mixins import SillyAuthUserMixin
from django.contrib.auth.models import AbstractUser

class User(SillyAuthUserMixin, AbstractUser):
    pass

```

**Just to let you know, you don't actually need to use this except maybe 'is_confirmed' :**

The mixin adds 2 attributes:

- is_confirmed : this is the one you need to check whether an account is confirmed or not. Once set to True, it is not expected to be ever set back to False. All new users are is_confirmed = False. When a superuser created with `./manage.py createsuperuser`, is_confirmed = True.
Note that it is different from 'is_active' which is related to some other django behaviors.
- new_email : used by django_silly_auth for email change requests.

and 2 methods:

- get_jwt_token() -> jwt token: used by django_silly_auth
- verify_jwt_token() -> a user object or None: used by django_silly_auth

## 03 Settings and urls

**settings.py**
```python
INSTALLED_APPS = [
    # ...
    # 3rd party
    'rest_framework',
    'rest_framework.authtoken',
    'django_silly_auth',  # <- here
]

# If used with Django Rest Framework
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
}

AUTH_USER_MODEL = '<wherever is your model>.User'  # <- necessary


# Optionnal, here the given values are the default ones.
SILLY_AUTH = {
    # General settings
    "SITE_NAME": None,  # str used in templates if provided
    "GET_ALL_USERS": False,  # True for dev only
    "PRINT_WARNINGS": True,  # print warnings to terminal

    # emails settings
    "EMAIL_TERMINAL_PRINT": True,  # print emails to terminal
    "EMAIL_VALID_TIME": 600,  # seconds

    # login / logout
    "ALLOW_LOGIN_ENDPOINT": True,  # activate this endpoint
    "LOGIN_REDIRECT": None,
    "ALLOW_LOGOUT_ENDPOINT": True,  # activate this endpoint

    # account creation
    "ALLOW_CREATE_USER_ENDPOINT": True,  # activate this endpoint
    "ALLOW_EMAIL_CONFIRM_ENDPOINT": True,  # activate this endpoint (hook for email link)
    "EMAIL_SEND_ACCOUNT_CONFIRM_LINK": True,
    "ACCOUNT_CONFIRMED_REDIRECT": None,
    "EMAIL_CONFIRM_ACCOUNT_TEMPLATE":
        "silly_auth/emails/confirm_email.txt",

    # password reset (forgotten password)
    "ALLOW_RESET_PASSWORD_ENDPOINT": True,  # activate this endpoint
    "EMAIL_SEND_PASSWORD_RESET_LINK": True,
    "EMAIL_RESET_PASSWORD_TEMPLATE":
        "silly_auth/emails/request_password_reset.txt",
    #   default frontend are classic django views, you can change it to
    #   your own views and/or templates
    "RESET_PASSWORD_ENDPOINT": "auth/password/reset/",
    "RESET_PASSWORD_TEMPLATE": "silly_auth/reset_password.html",
    "RESET_PASSWORD_DONE_TEMPLATE": "silly_auth/reset_password_done.html",
    "RESET_PASSWORD_DONE_URL_TO_SITE": None,  # http:// link to site if provided

}

```

**urls.py**
```python

urlpatterns = [
    path('admin/', admin.site.urls),
    path('auth/', include('django_silly_auth.urls')),  # <- here
]


```
You're good to go now !