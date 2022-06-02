Here are the steps to creating a new API Endpoint. First we need to create a new app. 

# Creating a new app
To create a new app within the project, use the command
`python manage.py startapp <app name>`

This will create the following under the app name directory:
* admin.py
* apps.py
* migrations/
* models.py
* tests.py
* views.py

To work with DRF, we also need to add a `serializers.py` file to this to serialize/de-serialize our data instances and `urls.py` to indicate the urls for our endpoints. 

This doc will break down what to do in each file to create an API endpoint. 

# Models.py

```python
from django.db import models

class World(models.Model):
    """World object"""
    name = models.CharField(max_length=255)
    population = models.IntegerField()

    def __str__(self):
        return self.name
```

# Serializers.py

# Views.py

# Urls.py

# Admin.py

# Tests.py

# Apps.py 

