# Django E-commerce

A multi-role e-commerce web app built with Django. Store admins manage categories and products, and customers browse, order and review them.

## Features

- Registration and login with two roles: **Admin** (store owner) and **Customer**
- Admin profile with store name, contact and store address
- Customer profile with address, contact and photo
- Admins add categories and products (price, stock, description, image)
- Customers view product details and place orders
- Payment method choice: cash on delivery or online
- Order status: Pending, In-Progress, Shipped, Delivered; payment status: Paid or Unpaid
- Product reviews with ratings

## Tech stack

- Python, Django
- SQLite
- Django templates with Bootstrap
- Pillow for product and profile images

## Getting started

```bash
git clone https://github.com/mdshoaibhasan/django_ecommerce.git
cd django_ecommerce
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django pillow
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/, register as Admin or Customer, then log in.

Set `DJANGO_SECRET_KEY` in your environment before running in production (see `.env.example`). Without it, a development-only key is used. `migrate` creates a fresh `db.sqlite3`, which stays out of git.

## Project structure

```
e_commerce/      Django project settings and URLs
e_commerceApp/   App: models, forms, views, templates
```

## Author

MD Shoaib Hasan ([@mdshoaibhasan](https://github.com/mdshoaibhasan))
