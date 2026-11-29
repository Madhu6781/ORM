# Ex02 Django ORM Web Application
# Date:
# AIM
To develop a Django application to store and retrieve data from a bank loan database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 cars

# PROGRAM
admin.py
```
from django.contrib import admin
from .models import DeliveryOrder


@admin.register(DeliveryOrder)
class DeliveryOrderAdmin(admin.ModelAdmin):
    list_display = ('order_id', 'customer_name', 'food_item', 'price', 'quantity', 'total_amount', 'order_status')
    ordering=('order_id',)
```
models.py
```
from django.db import models

class DeliveryOrder(models.Model):
    order_id = models.AutoField(primary_key=True)
    customer_name = models.CharField(max_length=100)
    food_item = models.CharField(max_length=100)
    price = models.IntegerField()
    quantity = models.IntegerField()
    total_amount = models.IntegerField()
    order_status = models.CharField(max_length=50)
```

# OUTPUT

<img width="1916" height="1023" alt="WEB EXP-2" src="https://github.com/user-attachments/assets/51f90242-ff94-4680-bde9-4f5b57fc3b84" />


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
