# Running the tests

**settings.py**
```python
SILLY_AUTH = {
    'AUTO_SET': 'TEST',
    #...
}
```

In the project's root:
```sh
coverage run ./manage.py test
# then
coverage report
```