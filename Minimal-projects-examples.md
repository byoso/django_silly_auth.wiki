## First

Be sure DSA is [installed](https://github.com/byoso/django_silly_auth/wiki/Installation) but use the **settings.py** configuration given here, your custom User created with the DSA mixin, and the DSA urls included into your **urls.py**.

## Django classic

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

Note that the `silly_auth/_test/_base.html` template may be a good start for your project, you can find its code on this github [here](https://github.com/byoso/django_silly_auth/blob/master/django_silly_auth/templates/silly_auth/_test/_base.html), you can copy/paste/modify this code into your own BASE_TEMPLATE file.

## Django Rest Framework

**settings.py**
```python
INSTALLED_APPS = [
    # ...
    # 3rd party
    'rest_framework',
    'rest_framework.authtoken',
    'django_silly_auth',

    # local
    "<app where your custom User is>",
]

AUTH_USER_MODEL = '<app where you custom user is>.User'


REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
}


EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'


# No need to add SILLY_AUTH for a minimal project, it is set for DRF by default.
```

+ makemigrations and migrate

[See the endpoints to test your application](https://github.com/byoso/django_silly_auth/wiki/API-endpoints)
