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

To work with DRF, we also need to add a `serializers.py` file to this to serialize/de-serialize our data instances. 

# Patterns
Here are some [design philosophies](https://docs.djangoproject.com/en/4.0/misc/design-philosophies/) that Django has used when creating the framework. 

## "fat models, thin views"
All business logic belongs in the "models", where "models" means models, managers and querysets. You should not put any domain logic in your views. This means that models should encapsulate all aspects of an object which is known as a the [Active Record](https://www.martinfowler.com/eaaCatalog/activeRecord.html) pattern. 

## Low Coupling and High Cohesion
The various layers described above shouldn't know about each other. For example, the database layer should know nothing about the view system. This means that when a change happens to say A, it allows B to change so that they are both the same (cohesive) rather than when A is changed, we also have to change B's behaviour (coupled). 


# Tips
Don't put any domain logic into your views / serializers. 

When creating an API view, use class-based APIView as it provides a better separate of the HTTP methods. 


