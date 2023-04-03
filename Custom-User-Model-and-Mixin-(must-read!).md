# You should read that before using DSA

## Custom User Model

You must have a custom model User created somewhere and then mix it with the provided mixin.


## SillyAuthUserMixin restrictions

### General restrictions

Both `username` and `email` are unique, if you want to overload the mixin, take a look at the code before breaking DSA.

`username` can not contain a "@".

The choice of DSA is to let the user log in with either his username or email in a unique credential field. So DSA uses the presence of a "@" in the entry to check if it is a username or an email.

### attributes and methods from the mixin:

- is_confirmed
- new_email
- get_jwt_token()
- verify_jwt_token()

You should avoid to use these names in you custom user model, or read DSA's mixin code before.
