# i18n

For now, DSA supports 2 languages:
- English
- French

(BTW you're welcome if you want to contribute with more translations, I'll add them. Use the .pot file in the source code for that ;) )

# How to set it up

**settings.py**
```python


MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.locale.LocaleMiddleware',  # <--- add this here, just after the SessionMiddleware
    #...
]

LANGUAGES = (
    ('en', _('English')),
    ('fr', _('French')),
)

LOCALE_PATHS = [
    "django_silly_auth/locale", 
]


LANGUAGE_CODE = 'en' # or 'fr' or whatever you prefer.

USE_I18N = True

```

**urls.py**
```python
from django.conf.urls.i18n import i18n_patterns
urlpattherns = [
    #...admin, your views, etc...
    path('', include('django_silly_auth.urls'))
]

urlpatterns += i18n_patterns(
     path('', include('django_silly_auth.urls')),                            
)

```

# Add a language switch widget in a classic template (optional, otherwise django will autodetect if a language is available)

**\_base.html** or wherever you want it
```html
{% load i18n %}

{% get_current_language as LANGUAGE_CODE %}
{% get_available_languages as LANGUAGES %}
{% get_language_info_list for LANGUAGES as languages %}

<!-- This could be a dropdown menu or anything, I show a link for the sake of simplicity -->
{% for language in languages %}
<a href="/{{ language.code }}/" class="dropdown-item">
  {{ language.name_local }}
</a>
{% endfor %}
```

