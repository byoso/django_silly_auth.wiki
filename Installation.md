
## 01 Install the package

```sh
pip install django-silly-auth
```

## 02 Get the '_users' app (best choice) OR add the mixin to your user model.

### Get the app '_users' from django_silly_auth

`./manage.py get_app_users`

You have now a new app called _users completely ready, modify the model.User to your taste.

### Add the mixin

You need to have a custom user model created somewhere. The mixin is before the AbstractUser if you use one.

You should include a good admin.py to handle your user model, take a good base from django itself (copy/paste only the UserAdmin class and its related imports in your own admin.py):

[original django admin.py](https://github.com/django/django/blob/main/django/contrib/auth/admin.py)

**users/models.py** (or wherever is your custom user model)
```python
from django_silly_auth.mixins import SillyAuthUserMixin
from django.contrib.auth.models import AbstractUser

class User(SillyAuthUserMixin, AbstractUser):
    pass

```
You will have to twick the forms quite the same way...

## 03 Settings and urls

**settings.py**
```python
INSTALLED_APPS = [
    # ...
    # 3rd party
    # these 2 only if you use DRF:
    'rest_framework',
    'rest_framework.authtoken',

    # Add this
    'django_silly_auth',
]

# at least for the migrations
USE_I18N = True

# and add this
AUTH_USER_MODEL = '<wherever is your model>.User'
LOGIN_URL = '/auth/classic_login/'  # or wherever is your login page


# If used with Django Rest Framework you need this:
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
}


## Site's email backend config
EMAIL_IS_CONFIGURED = False

if EMAIL_IS_CONFIGURED:
    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
else:
    EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'


SILLY_AUTH = {
    'AUTO_SET': 'TRY', # this setting for just trying, 'CLASSIC' or 'API' are the actual good settings.
    # set here the keys / values that you need
}

```

[Read about SILLY_AUTH settings here](https://github.com/byoso/django_silly_auth/wiki/SILLY_AUTH-settings-explained)


**urls.py**
```python

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('django_silly_auth.urls')),  # <- here
]


```
You should now [configure the emails](https://github.com/byoso/django_silly_auth/wiki/Configure-the-emails-of-the-site)

## 04 Migrations

run
```sh
./manage.py makemigrations
./manage.py migrate
```

And you'll be good to go !
