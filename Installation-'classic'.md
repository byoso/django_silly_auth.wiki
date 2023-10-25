## Installation example 'classic'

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
    'django_silly_auth',
]

# ...
AUTH_USER_MODEL = '<wherever is your model>.User'
LOGIN_URL = '/auth/classic_login/'


## Site's email backend config
EMAIL_IS_CONFIGURED = False

if EMAIL_IS_CONFIGURED:
    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
else:
    EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'

SILLY_AUTH = {
    "USE_CLASSIC_INDEX": False,
    "CLASSIC_INDEX_NAME": 'my_route_name_to_home_page',
    "BASE_TEMPLATE": "my_base.html",  # <- include the login/signup/logout buttons in the navbar or whatever
    "SITE_NAME": "My Super Site",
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

Your AUTH_USER_MODEL have been modified by the mixin, so you need to make the migrations for the app containing your custom user model.

run
```sh
./manage.py makemigrations <your custom user containing app>
./manage.py migrate
```

## 05 Include some buttons in your templates

**my_base.html**
```html

{% if user.is_authenticated %}
<a class="button is-warning" href="{% url 'classic_logout' %}">
  Log out
</a>
{% else %}
<a class="button is-primary" href="{% url 'classic_signup' %}">
  <strong>Sign up</strong>
</a>
<a class="button is-light" href="{% url 'classic_login' %}">
  Log in
</a>
{% endif %}
```

And you'll be good to go !
