
## 01 Install the package

```sh
pip install django-silly-auth
```

## 02 Add the mixin to your user model

Note that you need to have a custom user model created somewhere. The mixin is before the AbstractUser if you use one.

**users/models.py** (or wherever is your custom user model)
```python
from django_silly_auth.mixins import SillyAuthUserMixin
from django.contrib.auth.models import AbstractUser

class User(SillyAuthUserMixin, AbstractUser):
    pass

```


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

# and add this
AUTH_USER_MODEL = '<wherever is your model>.User'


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

################   the following is optional  ##################################################



# Optional, only write the ones you need to change
# here the given values are the default ones.

SILLY_AUTH = {
    # set here the keys / values that you need
}

```

[Read about SILLY_AUTH settings here](https://github.com/byoso/django_silly_auth/wiki/SILLY_AUTH-settings-explained)


**urls.py**
```python

urlpatterns = [
    path('admin/', admin.site.urls),
    path('auth/', include('django_silly_auth.urls')),  # <- here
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
