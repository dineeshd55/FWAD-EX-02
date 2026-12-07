EX-02  ORM Web Application
AIM

To develop a Django Application to store and retrieve data from a Course Registration Database using ORM.

DESIGN STEPS

STEP 1:
Clone the problem from GitHub

STEP 2:
Create a new app in Django project

STEP 3:
Enter the code for admin.py and models.py

STEP 4:
Detect changes and create migration files that describe how to modify the database schema

STEP 5:
Execute the migration files and update the database schema to match your Django models

STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

STEP 7:
Apply the migration files of the created app to the database

STEP 8:
Execute Django admin using localhost and create details for 10 entries

PROGRAM:

''' admin.py

from django.contrib import admin from .models import Student admin.site.register(Student)

model.py

from django.db import models class Student(models.Model): name = models.CharField(max_length=100) register_number = models.IntegerField(unique=True) department = models.CharField(max_length=50) course = models.CharField(max_length=100) email = models.EmailField() def str(self): return self.name
'''

OUTPUT:
<img width="1917" height="900" alt="Screenshot 2026-12-07 160247" src="https://github.com/user-attachments/assets/91973ec6-e68a-4450-8851-ae211403fab6" />
<img width="1900" height="1022" alt="Screenshot 2026-12-07 160317" src="https://github.com/user-attachments/assets/9350e37c-51d1-4a38-bfd2-8af780380478" />

RESULT

Thus, the program for creating a Course Registration Database  using ORM has been executed successfully.
