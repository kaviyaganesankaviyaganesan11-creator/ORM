# <img width="1086" height="512" alt="Screenshot 2026-11-29 201635" src="https://github.com/user-attachments/assets/f9a409b6-fbf9-46a6-95f7-f52fa508ec1b" />
Ex02 Django ORM Web Application
## Date: 

## AIM
To create a Django web application to manage car details using Models and Django Admin.

## ENTITY RELATIONSHIP DIAGRAM

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
admin.py

from django.contrib import admin
from .models import Cars,CarsAdmin
admin.site.register(Cars,CarsAdmin)

models.py

from django.db import models
from django.contrib import admin
class Cars(models.Model):
    mid=models.IntegerField()
    mname=models.CharField(max_length=100)
    collection=models.IntegerField()
    year=models.IntegerField()
    rating=models.FloatField()

class CarsAdmin(admin.ModelAdmin):
    list_display=('mid','mname','collection','year','rating')


## OUTPUT
<img width="1086" height="512" alt="Screenshot 2026-11-29 201635" src="https://github.com/user-attachments/assets/8cc7ab91-e2f5-4f6e-8cb6-16ecf423d40f" />


## RESULT
Thus, the Django application for managing car details was created successfully, and the car records were displayed in the Django Admin panel.
