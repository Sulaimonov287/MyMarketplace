# 🛒 MyMarketplace — Django E-commerce Store

An online store built with Django: product catalog, shopping cart, checkout and order history.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)

## ✨ Features

- User registration and login
- **Product catalog** with categories and images
- Create / delete products
- **Shopping cart** with quantities
- **Checkout** with full name, phone, address and delivery date
- **Order history** — order items keep the price at the moment of purchase
- Django **signals** for automatic actions on model events

## 🛠 Tech stack

Python · Django · Django ORM · Django Forms · Signals · HTML/CSS · SQLite

## ▶️ Run locally

```bash
git clone https://github.com/Sulaimonov287/MyMarketplace.git
cd MyMarketplace
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django pillow
python manage.py migrate
python manage.py runserver
```

## 📸 Screenshots

<!-- add screenshots, e.g. ![Home](media/products/home.png) -->
