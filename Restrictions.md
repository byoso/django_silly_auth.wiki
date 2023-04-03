# Some restrictions in the model User

## You must have a custom model User created somewhere
And then use the provided mixin.


## SillyAuthUserMixin restrictions

Both `username` and `email` are unique.

`username` can not contain a "@".

The choice of DSA is to let the user log in with either his username or email in a unique credential field. So DSA uses the presence of a "@" in the entry to check if it is a username or an email.