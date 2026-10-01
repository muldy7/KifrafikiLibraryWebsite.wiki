# Django Summary 
The following is a small summary of the process for making changes to the website using the Django framework. 

## How to make changes to a model
Django documentation for models can be found here: [Django models](https://docs.djangoproject.com/en/6.1/topics/db/models/)

Once a model is created or revised the following steps need to be done:
1. `python manage.py makemigrations` 
2. If that executes successfully, the `python manage.py migrate`
3. Once the database is migrated it should be fully functional. If something goes wrong you may have to go back and deletes some of the migration files in `\kirafiki_website\"app_name"\migrations`.
4. For a new model to be viewed on the admin page, it must be registered in the `admin.py` file for its respective app. For example: `admin.site.register(DictionaryEntry)`.

## How to add or change a view 
1. The view must first be written in the respective `views.py` file for whichever app you are working on. This can be done with [Class-based views](https://docs.djangoproject.com/en/6.1/topics/class-based-views/) or function-based views. 
2. The view must be added to the app's `urls.py` file. 
3. The view must have a `.html` file in the app's `template` folder for the view to be useable on the website. 
4. Please write test code in the app's `tests.py` file to test the view's basic functionality and any possible bugs. The Django documentation for testing is very helpful: [Django testing](https://docs.djangoproject.com/en/6.1/topics/testing/). The idea is that once these tests are written they can be ran with `python manage.py test [app name]` and should always pass unless something breaks. The more tests the better!