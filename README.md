# Ex02 Django ORM Web Application

## Date:26-11-2026
---
##REG NO:26016351
---
## AIM

To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).

## ENTITY RELATIONSHIP DIAGRAM

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    RESTAURANT ||--o{ MENU_ITEM : offers
    ORDER ||--o{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : included_in
```

## DESIGN STEPS

### STEP 1:
Clone the problem repository from GitHub.

### STEP 2:
Create a new Django project named `FoodHub` and an app named `foodapp`.

### STEP 3:
Enter the required code in `models.py` and `admin.py` to create and manage the database models.

### STEP 4:
Execute Django migrations and create a superuser to access the Django Admin page.

### STEP 5:
Open Django Admin and create records for customers, restaurants, menu items, orders and order items.

## PROGRAM

The complete application models and Django Admin code are included below. The source files are also available in the `FoodHub/foodapp/` directory.

### `FoodHub/foodapp/models.py`

```python
from django.db import models


class Customer(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=15)
    address = models.TextField()

    def __str__(self):
        return self.name


class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    address = models.TextField()
    phone = models.CharField(max_length=15)

    def __str__(self):
        return self.name


class MenuItem(models.Model):
    restaurant = models.ForeignKey(
        Restaurant, on_delete=models.CASCADE
    )
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    description = models.TextField()

    def __str__(self):
        return self.name


class Order(models.Model):
    customer = models.ForeignKey(
        Customer, on_delete=models.CASCADE
    )
    order_date = models.DateTimeField(auto_now_add=True)
    status = models.CharField(max_length=30, default="Pending")

    def __str__(self):
        return f"Order {self.id} - {self.customer.name}"


class OrderItem(models.Model):
    order = models.ForeignKey(
        Order, on_delete=models.CASCADE
    )
    menu_item = models.ForeignKey(
        MenuItem, on_delete=models.CASCADE
    )
    quantity = models.PositiveIntegerField(default=1)

    def __str__(self):
        return self.menu_item.name
```

### `FoodHub/foodapp/admin.py`

```python
from django.contrib import admin
from .models import Customer, Restaurant, MenuItem, Order, OrderItem


@admin.register(Customer)
class CustomerAdmin(admin.ModelAdmin):
    list_display = ('id', 'name', 'email', 'phone')


@admin.register(Restaurant)
class RestaurantAdmin(admin.ModelAdmin):
    list_display = ('id', 'name', 'phone', 'address')


@admin.register(MenuItem)
class MenuItemAdmin(admin.ModelAdmin):
    list_display = ('id', 'name', 'restaurant', 'price')


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ('id', 'customer', 'order_date', 'status')


@admin.register(OrderItem)
class OrderItemAdmin(admin.ModelAdmin):
    list_display = ('id', 'order', 'menu_item', 'quantity')
```

Run the Django project and open `/admin/` to manage these records.

## OUTPUT
![alt text](<FoodHub/Screenshot 2026-11-26 190858.png>)
![alt text](<FoodHub/Screenshot 2026-11-26 190948.png>)
![alt text](<FoodHub/Screenshot 2026-11-26 191019.png>)
![alt text](<FoodHub/Screenshot 2026-11-26 191049.png>)
## RESULT

Thus, the Django application for managing an online food delivery platform using Object Relational Mapping (ORM) was executed successfully.
