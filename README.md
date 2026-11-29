# Ex02 Django ORM Web Application

## Date:
26-11-2026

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

The complete program is available in the `FoodHub/foodapp/` directory.

- `models.py` – Defines Customer, Restaurant, MenuItem, Order and OrderItem models.
- `admin.py` – Registers the models in Django Admin.

## OUTPUT
![alt text](<FoodHub/Screenshot 2026-11-26 190858.png>)
![alt text](<FoodHub/Screenshot 2026-11-26 190948.png>)
![alt text](<FoodHub/Screenshot 2026-11-26 191019.png>)
![alt text](<FoodHub/Screenshot 2026-11-26 191049.png>)
## RESULT

Thus, the Django application for managing an online food delivery platform using Object Relational Mapping (ORM) was executed successfully.