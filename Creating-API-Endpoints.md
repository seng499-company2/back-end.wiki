Here are the steps to creating a new API Endpoint. This code can be found within the `tutorial` branch of this repo. 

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

To work with DRF, we also need to add a `serializers.py` file to this to serialize/de-serialize our data instances and `urls.py` to indicate the urls for our endpoints. Also make sure to add the app name to the project's `INSTALLED_APPS` list in its settings file.  

Now that we have the application setup, we will break down what to do in each file to create a basic API endpoint. 

# Apps.py
This is the configuration file for your application. 

```python
from django.apps import AppConfig

class HelloWorldConfig(AppConfig):
    default_auto_field = 'django.db.models.AutoField'
    name = 'hello_world'
```
This configuration indicates that we have an app named hello_world. This is the app name that we have added to the project's settings file.
We also have configured a default primary key for our models if no primary key is given. If you would prefer to provide your own primary key for the models, see the [models.py](#models.py) section. 


# Models.py
A model is the source of information about your data. It contains the fields and behaviours of the data you are storing in the database. Generally, each model maps to a single database table. 

Each attribute of the model represents a database field. 
The first step is creating your model.

```python
from django.db import models

class World(models.Model):
    name = models.CharField(max_length=255)
    population = models.IntegerField()

    def __str__(self):
        return self.name
```
This will create a World table in your database that has an id field, name char field, and population int field. If we want to set the primary key here, we would add the primary key argument to field, `(primary_key=True)`

E.g. `id = models.AutoField(primary_key=True)`


### __str__()
This method returns a string representation of any object. It is what Django will use whenever a model instance needs to be displayed as a string, like in the admin interface described below. It is recommended to always define this method since the default method is not useful.  

## Generating SQL Script
Once the model is created, we need to create the script to create this table within our database. To do this run the command:
```
docker-compose exec web python manage.py makemigrations
```
This will create a file within the `migrations`folder that contains the script to apply this model to the database. 

Since we now have the script, apply it to the db. 
```
docker-compose exec web python manage.py migrate
```
Now the world table will appear within your database. 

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
A serializer allows complex data like querysets and model instances to be converted into native Python which than can be easily converted into JSON or other content types. They also allow for deserialization, which allows parsed data to be converted back into complex types, after first validating the incoming data. 

To allow our serializer to map closely to our Django model, we want to the DRF `ModelSerializer` class. It will automatically create a serializer with fields that correspond to the model fields. It will also do the following:
* automatically generate validators for the serializer
* include default implementations of .create() and .update()

```python
from rest_framework import serializers
from .models import World

class WorldSerializer(serializers.ModelSerializer):
    class Meta:
        model = World
        fields = ['id', 'name', 'population']
```
Here we are specify the model and its' fields that we want to be serialized.

### Create() and Update()
Create() creates and returns a new instance of the object given valid data and update() updates and returns an existing object given valid data.

# Views.py
Views encapsulate the logic for processing a request and returning a response. 
There are many ways to write views and DRF provides many different methods based on speed and extensibility. A good overview of the difference ways can be found [here](https://medium.com/analytics-vidhya/django-rest-framework-views-generic-views-viewsets-simplified-ff997ea3205f)

To get the most functionality with least amount of code, it is recommended to use ViewSets, It defines 6 common read-write actions and provides a simple way to register all URL configurations. 

```python
from rest_framework import viewsets
from .serializers import WorldSerializer
from .models import World
 
class WorldViewSet(viewsets.ModelViewSet):
    queryset = World.objects.all()
    serializer_class = WorldSerializer
```
In this viewset, we have `queryset` which is used to return objects from this view and `serializer_class` which is used to validating and deserializing input, and serializing output. We can add other [attributes](https://www.django-rest-framework.org/api-guide/generic-views/#attributes) as well. One that may be important is the `lookup_field` to specify the model field that is used to find the individual model instances, by default is it set to to 'pk'/ 
By using ModelViewSet class, we get the implementation for various actions. These actions are .list(), .retrieve(), .create(), .update(), .partial_update(), and .destroy().

With these 6 actions, it opens up an `worlds/{pk}` endpoint for our REST API methods. Here are some useful examples:
* list (GET /worlds/)- list info about some/all worlds
* create(POST /worlds/) - add info about a new world
* retrieve (GET /worlds/{pk}) - get info about a particular world
* update (PUT /world/{pk}) - update info about a particular world
* partial_update(PATCH /worlds/{pk}) - update info (without validating all fields) about a particular world
* destroy (DELETE /worlds/{pk}) - delete info about a particular worlds


### Additional Actions
If we would like to add more actions to our ViewSet, we can use the `@action()` operator to define another method. See [DRF action documentation](https://www.django-rest-framework.org/api-guide/viewsets/#marking-extra-actions-for-routing) for an example along with more information. 

However if you find you'd rather have more control over your views, there are two alternatives. 
1. If you would prefer to implement specific use cases, use class-based Views with [APIView](https://www.django-rest-framework.org/api-guide/views/#class-based-views). 
2. If you would prefer having some actions implemented but not all of the ones provided by ViewSets use [Generic views and Mixins](https://www.django-rest-framework.org/api-guide/generic-views/) to select the actions you want. 

Please note that each view has a different way of implementing URLs. 

# Urls.py
Urls file defines the URL routing to Django so you can wire you view logic to a set of URLs. 

```python
from django.urls import path, include
from rest_framework import routers
from .views import WorldViewSet


router = routers.SimpleRouter()
router.register('worlds', WorldViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

Here are we using DRF's simple router that includes routes for all of the default actions we defined in our ViewSet above. We then register a URL prefix, in this case the word `worlds` is used for the set of routes along with the ViewSet we want to use. 

One other thing we need to do, is register our URLs with the project. To do this, we need to modify our project's URL file to include the new urls. 
```python
from django.contrib import admin
from django.urls import path, re_path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    re_path('api/(?P<version>(v1|v2))/', include('hello_world.urls'))
]
```
Here we have defined two paths, one for our admin site and another with contains all of the hello world urls we defined above. We use re_path for our hello world urls sicne allows for regular expression within our path. Here we need it to support our versioning because it is good practice to add versioning when creating APIs. To learn more about API versioning with DRF, checkout this [document](https://www.django-rest-framework.org/api-guide/versioning/). 

# Test.py
Now let's test our API to make sure it is working. 

We first need to create our API client to setup all of the HTTP request methods. We are also going to add some data within our database to use for testing through the `setup()` and `create_world()` methods. 

With everything in place, we can create our `GetWorldTest`. 

```python
from django.urls import reverse
from rest_framework.test import APITestCase, APIClient
from rest_framework.views import status
from .models import World
from .serializers import WorldSerializer


class BaseViewTest(APITestCase):
    client = APIClient()

    @staticmethod
    def create_world(name="", population=0):
        if name != "" and population != 0:
            World.objects.create(name=name, population=population)

    def setUp(self):
        # add test data
        self.create_world("Mars", 1)
        self.create_world("Earth", 5)
        self.create_world("Neptune", 23)

class GetWorldsTest(BaseViewTest):
    def test_get_all_world(self):
        response = self.client.get(
            reverse("world-list", kwargs={"version": "v1"})
        )

        expected = World.objects.all()
        serialized = WorldSerializer(expected, many=True)
        self.assertEqual(response.data, serialized.data)
        self.assertEqual(response.status_code, status.HTTP_200_OK)
```

The `GetWordTest` class contains all the tests for the /worlds/ endpoint. In this case, we have the method `test_get_all_world` to test the `get /api/v1/worlds/` endpoint. We first specify the url that the client wants to hit using Django's reverse method. It uses the queryset attribute of the ViewSet to figure out `world-list` name. See [DRF Router Documentation](https://www.django-rest-framework.org/api-guide/routers/#usage) to find out the URL patterns created. Using the URL, we call get on our client to receive a response. We then use assertEqual to make sure that the response matches the data pulled from our database. 

Run test with this command
```
docker-compose run web python manage.py test
```
It will create the necessary containers and run the test we've created. 

# Wrapping Up

Now we should have all of our components within the application. To test the application run
```
docker-compose up --build
``` 
Go to `http://0.0.0.0:8000/api/v1/worlds/` to see our endpoint. Here you can also see that we can create a new world through the `post` button. We are also able to view a specific world by appending the primary key to the url like `http://0.0.0.0:8000/api/v1/worlds/1/`. Here we are able to see the other actions we can take such as updating through the `put` button and deleting the object through the `delete` button. 

You can also check out the admin interface by going to `http://0.0.0.0:8000/admin/`. Here you can view all of the world data along with group and users data. 
