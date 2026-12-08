# Ex02 Django ORM Web Application
## Date: 

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## PROCEDURE

Step 1: Open Notepad on the computer to write the Python code for the Django application.

Step 2: Open Command Prompt and install Django using the command pip install django.

Step 3: Create a new Django project named fooddelivery using the command django-admin startproject fooddelivery.

Step 4: Move into the project folder using the command cd fooddelivery.

Step 5: Create a Django application named orders using the command python manage.py startapp orders.

Step 6: Open the fooddelivery project folder and edit the required Python files using Notepad.

Step 7: Open settings.py in Notepad and add the application name orders to the INSTALLED_APPS section.

Step 8: Open models.py inside the orders folder in Notepad and write Python code to create models for Restaurant, FoodItem, Customer, Order and OrderItem.

Step 9: Use Django ORM relationships such as ForeignKey to connect restaurants, food items, customers and orders.

Step 10: Open admin.py in Notepad and register all the models to display them in the Django admin panel.

Step 11: Save all the Python files created or modified in Notepad.

Step 12: Open Command Prompt and execute python manage.py makemigrations to create database migration files.

Step 13: Execute python manage.py migrate to create the required database tables.

Step 14: Create an administrator account using python manage.py createsuperuser.

Step 15: Start the Django development server using python manage.py runserver.

Step 16: Open a web browser and enter http://127.0.0.1:8000/admin/ in the address bar.

Step 17: Log in using the administrator username and password to access the application.

Step 18: Add and manage restaurant details, food items, customer information and food orders through the admin panel.

Step 19: Verify that all the records are stored and managed successfully using Django ORM.


## PROGRAM



## OUTPUT



## RESULT:
Thus, the Django application for an online food delivery platform was successfully developed using Python and Django ORM. Restaurant details, food items, customer information and orders were stored and managed through the Django admin panel.
