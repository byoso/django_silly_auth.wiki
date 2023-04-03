# Configure emails

The emails config is not directly related with django-silly-auth, but DSA uses emails for confirmations, so you'd probably want to configure it properly, in a very simple way:


**settings.py**
```python

## Site's email config
EMAIL_IS_CONFIGURED = False

if EMAIL_IS_CONFIGURED:
    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
else:
    EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
# for testing email easily and free: https://mailtrap.io/
EMAIL_HOST = "mail03.lwspanel.com"
EMAIL_HOST_USER = "no-reply@xxxxxx.fr"
EMAIL_HOST_PASSWORD = "xxxxxx"
EMAIL_PORT = 587
# TLS/SSL is better on if available, otherwise keep it off
EMAIL_USE_TLS = False

```