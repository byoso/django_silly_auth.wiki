
## Overload CLASSIC_INDEX and CLASSIC_ACCOUNT templates
### Overload the templates
Even if you keep USE_CLASSIC_INDEX and USE_CLASSIC_ACCOUNT True, you absolutely must change the templates to your own ones in CLASSIC_INDEX and CLASSIC_ACCOUNT, the provided ones are too generic to be used, the index is the first page of your project, it deserves some attention.


### Overload the views properly
Set USE_CLASSIC_INDEX / ACCOUNT to False, make your own views, but **be sure to route the url with the names `classic_index` or `classic_account`**, otherwise the redirections with the rest of DSA will not work.

e.g your **urls.py**
```python
urlpatterns = [
    path('your/path_to_index/', your.views.your_index, name='classic_index'),
    path('your/path_to_account/', your.views.your_account, name='classic_account'),
]
# the names must remain "classic_index" and "classic_account"
```

## Overload a template
It is quite easy, just add the wanted parameter in you settings.SILLY_AUTH dictionary, and set your template path in the usual django way.
e.g:
```python
SILLY_AUTH = {
    # ...
    CLASSIC_INDEX = "my_project/index.html",
    CLASSIC_ACCOUNT = "my_project/account.html"
}
```


