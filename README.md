@'
# Ex.05 Complex Problem: Restaurant Website

## Date: 03/11/2026

## AIM:
To develop a Restaurant website to display the food items, administration team, and contact details using custom HTML, CSS, and Django.

## COLOR SCHEME:
- **Primary Header & Footer Background:** Deep Burgundy (`#5D101D`)
- **Accent & Active Navigation Highlight:** Warm Royal Gold (`#D4AF37`)
- **Page Background:** Soft Ivory Cream (`#FFFDF7`)
- **Card Surface & Text:** Pure White (`#FFFFFF`) and Charcoal Gray (`#2B2B2B`)

## DESIGN STEPS:

### Step 1:
Requirement collection and layout planning for the 4-page restaurant website.

### Step 2:
Creating the navigation bar, gradient banner, grid layouts, and footer using custom HTML and CSS without external frameworks.

### Step 3:
Adding 12 food items on the Menu page, 6 staff members on the Administration page, and full contact details on the Contact Us page.

### Step 4:
Choosing the Deep Burgundy (`#5D101D`) and Royal Gold (`#D4AF37`) color scheme and adding author credit in the footer.

### Step 5:
Configuring Django templates, static files, `views.py`, and `urls.py`.

### Step 6:
Executing and verifying all pages in localhost using `runserver`.

## PROGRAM:

### home.html
```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Royal Spice Kitchen - Home</title><link rel="stylesheet" href="{% static 'style.css' %}"></head>
<body>
    <header><h1>ROYAL SPICE KITCHEN</h1><nav><a href="{% url 'home' %}" class="active">Home</a><a href="{% url 'menu' %}">Menu</a><a href="{% url 'administration' %}">Administration</a><a href="{% url 'contact' %}">Contact Us</a></nav></header>
    <section class="banner"><h2>30% Off This Weekend!</h2><p>Experience authentic South Indian and North Indian culinary heritage crafted fresh every day.</p></section>
    <div class="container"><div class="grid-3">
        <div class="card"><img src="{% static 'images/food1.jpg' %}" alt="Our New Menu"><h3>Our New Menu</h3><p>Explore our curated selection of 12+ signature biryanis, curries, tandoori platters, and traditional desserts.</p></div>
        <div class="card"><img src="{% static 'images/food2.jpg' %}" alt="Book a Table"><h3>Book a Table</h3><p>Reserve your dining experience for family gatherings, corporate lunches, and weekend celebrations.</p></div>
        <div class="card"><img src="{% static 'images/food3.jpg' %}" alt="Opening Hours"><h3>Opening Hours</h3><p>Mon - Fri: 11:00 AM - 10:30 PM<br>Sat - Sun: 10:00 AM - 11:30 PM</p></div>
    </div></div>
    <footer><p>&copy; 2026 Royal Spice Kitchen | Designed and Developed by KATHIR T. K.</p></footer>
</body>
</html>