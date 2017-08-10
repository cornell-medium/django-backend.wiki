https://docs.djangoproject.com/en/1.11/topics/migrations/

TLDR:  

detect changes with: 

`python manage.py makemigrations` 

update/create database tables with: 

`python manage.py migrate`

CAVEAT:

Sometimes django fails to detect an app, so the above won't do anything. Simply run the previous commands followed by the app name in order to fix, ie:

`python manage.py migrate <app name>`