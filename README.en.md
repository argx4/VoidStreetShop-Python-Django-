<div align="center">

# VoidStreetShop

**Online clothing store built with Django**

[![Українська](https://img.shields.io/badge/Мова-Українська-555555?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/Lang-English-0057B7?style=for-the-badge)](README.en.md)


[Live Demo](https://voidstreetst.pythonanywhere.com/) • [Features](#-key-features) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## Table of Contents

- [About the Project](#-about-the-project)
- [Screenshots](#-screenshots)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Configuration & Deployment](#-configuration--deployment)
- [Main Routes](#-main-routes)

---

## 📌 About the Project

**VoidStreetShop** is a complete e-commerce web application built with **Django 5.0**. It covers the full customer journey: browsing the catalog, filtering by categories and searching products, selecting sizes, adding items to the shopping basket without page reloads, and submitting orders directly to email via **EmailJS**.

> 🌐 **Live Demo:** https://voidstreetst.pythonanywhere.com/

---

## 📸 Screenshots

### Product Catalog
| Desktop Version | Mobile Version |
| :---: | :---: |
| <img src="docs/screenshots/catalogPC.png" alt="Catalog — Desktop Version" width="600"> | <img src="docs/screenshots/CatalogMobile.png" alt="Catalog — Mobile Version" width="200"> |

### Product Detail (Carousel & Zoom)
| Desktop Version | Mobile Version |
| :---: | :---: |
| <img src="docs/screenshots/product-detailPC.png" alt="Product Detail — Desktop Version" width="600"> | <img src="docs/screenshots/product-detailMobile.png" alt="Product Detail — Mobile Version" width="200"> |

### Shopping Basket
| Desktop Version | Mobile Version |
| :---: | :---: |
| <img src="docs/screenshots/basketPC.png" alt="Shopping Basket — Desktop Version" width="600"> | <img src="docs/screenshots/basketMobile.png" alt="Shopping Basket — Mobile Version" width="200"> |

### Order Checkout
| Desktop Version | Mobile Version |
| :---: | :---: |
| <img src="docs/screenshots/order-createPC.png" alt="Order Checkout — Desktop Version" width="600"> | <img src="docs/screenshots/order-createMobile.png" alt="Order Checkout — Mobile Version" width="200"> |

---

## ✨ Key Features

### Catalog & Navigation
- **Responsive Pagination:** displays **9 products** per page on desktop and **5 products** per page on mobile devices with clear page navigation controls.
- **Filtering & Search:** category-based filtering and catalog search by product name or characters.
- **Product Visibility Control:** products can be marked as "Inactive" in the admin panel, blocking direct URL access to inactive product pages.

### Product Detail Page
- **Image Gallery & Zoom:** product photo carousel, hover zoom (magnifying glass) on desktop, and support for viewing/uploading size chart images.
- **Size Selection & AJAX Basket:** adding a product to the basket works asynchronously without reloading the page and shows a confirmation message.

### Shopping Basket & Checkout
- **Session-Based Basket:** stores items per user session with size selection, item quantity calculation, and total order price.
- **Header Cart Counter:** live badge counter showing the total number of items in the basket.
- **EmailJS Order Submission:** sends completed checkout forms directly to email via **EmailJS**. Checkout is restricted if the basket is empty.

### Responsiveness & Administration
- **Mobile-Ready UI:** all pages adapt cleanly across mobile, tablet, and desktop viewports, with a configured favicon.
- **Django Admin:** full management of products, images, sizes, categories, and active status.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, Django `5.0.1`, Pillow `11.0.0` |
| **Database** | SQLite (default) / PostgreSQL (`psycopg 3.2.5`, `psycopg2 2.9.10`) |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, EmailJS |
| **Deployment** | PythonAnywhere |

---

## 📂 Project Structure

```text
VoidStreetShop-Python-Django-/
├── shop2/                  # Core project configuration (settings.py, urls.py, wsgi.py, asgi.py)
├── product/                # Catalog, product details, checkout, and info pages app
│   ├── migrations/         # Database migrations for products and categories
│   ├── templates/          # HTML templates (base, catalog, productdetail, ordcreate, contact, delivret)
│   ├── models.py           # ProductCategory and Product models
│   ├── views.py            # Catalog, product detail, and checkout views
│   └── admin.py            # Admin panel registration
├── Basket/                 # Shopping basket app
│   ├── migrations/         # Database migrations for basket
│   ├── templates/          # Basket page template (basket.html)
│   ├── context_processors.py # Global basket item counter
│   ├── models.py           # Basket model (linked via session_key)
│   └── views.py            # Add, remove, and clear basket actions
├── static/                 # Static assets (CSS, JS, favicon)
│   ├── css/                # Page and basket counter stylesheets
│   ├── js/                 # Scripts for catalog, product detail, basket, and checkout
│   └── fav/                # Site favicon (favicon.ico)
├── media/                  # Uploaded product images and size charts
├── manage.py               # Django management utility
├── requirements.txt        # Python dependencies
├── README.md               # Documentation (Ukrainian)
└── README.en.md            # Documentation (English)
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/argx4/VoidStreetShop-Django.git
cd VoidStreetShop-Django
```

### 2. Create and activate a virtual environment
```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Apply database migrations
```bash
python manage.py migrate
```

### 5. Create a superuser (optional)
```bash
python manage.py createsuperuser
```

### 6. Run the development server
```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`, and the admin panel at `http://127.0.0.1:8000/admin/`.

---

## ⚙️ Configuration & Deployment

- **Database:** SQLite (`db.sqlite3`) is configured by default in `shop2/settings.py`. You can switch `DATABASES` to PostgreSQL or another supported engine (`psycopg` and `psycopg2` are already included in `requirements.txt`).
- **Production Checklist:** before deploying to production, set `DEBUG = False`, configure `ALLOWED_HOSTS`, move `SECRET_KEY` to environment variables, and collect static files:
  ```bash
  python manage.py collectstatic
  ```
- **EmailJS:** verify your EmailJS keys and template IDs in `static/js/ordercreatejs/` so order notifications are delivered to your target inbox.

---

## 🔗 Main Routes

| URL | Description |
| :--- | :--- |
| `/` | Home page and product catalog |
| `/product/<id>` | Product detail page |
| `/basket/` | Shopping basket |
| `/basket/add/<product_id>` | Add product to basket |
| `/basket/remove/<basket_id>` | Remove item from basket |
| `/basket/clear/` | Clear entire basket |
| `/ordercreate/` | Order checkout page |
| `/contact/` | Contact page |
| `/delivret/` | Delivery & returns info |
| `/admin/` | Django Admin panel |
