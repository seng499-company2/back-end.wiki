Here are the steps to creating a new API Endpoint. This code can be found within the tutorial branch of this repo. 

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
A model is the source of information about your data. It contains the fields and behaviours of the data you are storing in the database. Generally, each model maps to a single database table. 

Each attribute of the model represents a database field. 
The first step is creating your model. This will be converted into 

```python
from django.db import models

class World(models.Model):
    """World object"""
    name = models.CharField(max_length=255)
    population = models.IntegerField()

    def __str__(self):
        return self.name
```

# Admin.py

When developing a Django application, it will automatically create an admin interface where you can manage the content on the site. It can be reached by an admin endpoint (`/admin/`) which allows you view your data and modify it as needed. 

To access this interface, we first need to create an admin user in our database. This can be done with the command:
```
docker-compose exec web python manage.py createsuperuser --email admin@example.com --username admin
```
It will ask you to set a password. This will be used to login into your app as admin later on. 

Next decide what application models should be editable in the admin interface. For these models, you need to register with the admin. To do this, add your model to admin.py, so it can be access from the admin page. 

```python
from django.contrib import admin
from .models import World

admin.site.register(World)
```
Here we registered the World model within the admin page. 

# Serializers.py

# Views.py

# Urls.py

# Tests.py

# Apps.py 

