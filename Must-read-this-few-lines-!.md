## Django classic or DRF ?
By default, Django Silly Auth is set for DRF, but both Django 'classic' and DRF are supported by DSA. Configure DSA through a settings.SILLY_AUTH variable.

## Custom User Model

You must have a custom model User created somewhere and then mix it with the provided mixin.
(explained in [installation](https://github.com/byoso/django_silly_auth/wiki/Installation))

## Credentials behavior

The choice of DSA is to allow the user to log in with either his email or his username in the same field. This behavior can not be changed, so if you decide to use DSA, you have to go with it. This behavior implies the technical choices explained below.

### For user creation

Creating a user with DSA requires both:
- a username (unique)
- a valid email (unique)
- a password

### For login
2 credentials are needed:
- a credential : that can be either a username OR an email, in the same 'credential' field
- a password

### is_active and is_confirmed
DSA creates new users with `is_active = True` and `is_confirmed = False`. All DSA is based on `is_confirmed`. Setting a `user.is_active = False` will simply ban the user from all authentication possible. When an unconfirmed user still have the possibility to get confirmed back, only the admin can reactivate an inactive user.

## SillyAuthUserMixin restrictions

### General restrictions

Both `username` and `email` are unique, if you want to overload the mixin, take a look at the code before breaking DSA.

`username` can not contain a "@".

The choice of DSA is to let the user log in with either his username or email in a unique credential field. So DSA uses the presence of a "@" in the entry to check if it is a username or an email.

### attributes and methods from the mixin:

The mixin adds or overloads 5 attributes:

- id: is an UUID
- email: is unique
- username : modified error message because "@" is not allowed in a username with DSA. You can of course overload the provided mixin in your custom user, but make sure the username remains **unique** and "@" not allowed, or DSA will break, the rest is not an issue.
- is_confirmed : Unless you want to customize DSA's behavior, don't touch this attribute. This is the one you need to check whether an account is confirmed or not. Once set to True, it is not expected to be ever set back to False. All new users are is_confirmed = False. When a superuser created with `./manage.py createsuperuser`, is_confirmed = True.
Note that it is different from 'is_active' which is related to some other django behaviors.
- new_email : used by DSA for email change requests.

adds 2 methods:

- get_jwt_token() -> jwt token: used by django_silly_auth
- verify_jwt_token() -> a user object or None: used by django_silly_auth
- \_\_str__(): it is a "better than nothing" \_\_str__, you'll probably overload this one in you own model.

and overloads 2 for the model validation:
- clean
- save

You should avoid to use these names in you custom user model, or read DSA's mixin code before.
