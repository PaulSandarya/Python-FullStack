# Django Framework: Complete Study Material & Technical Guide

### Concepts, Example Code, Real-Time Scenarios & Practice Problems with Solutions

---

## Table of Contents

1. [Introduction & MVT Architecture](#1-introduction--mvt-architecture)
2. [Project Setup, Settings & Environment Management](#2-project-setup-settings--environment-management)
3. [URL Routing & Request-Response Lifecycle](#3-url-routing--request-response-lifecycle)
4. [Models, Django ORM & Migrations](#4-models-django-orm--migrations)
5. [Views (FBVs vs. CBVs) & Generic Views](#5-views-fbvs-vs-cbvs--generic-views)
6. [Templates & Template Inheritance](#6-templates--template-inheritance)
7. [Forms, ModelForms & Validation](#7-forms-modelforms--validation)
8. [Django Admin Customization](#8-django-admin-customization)
9. [Authentication, Authorization & Permissions](#9-authentication-authorization--permissions)
10. [Middleware & Signals](#10-middleware--signals)
11. [Django REST Framework (DRF) for APIs](#11-django-rest-framework-drf-for-apis)
12. [Performance Optimization & Caching](#12-performance-optimization--caching)
13. [Security Best Practices](#13-security-best-practices)
14. [Testing in Django](#14-testing-in-django)
15. [Deployment & Production Checklist](#15-deployment--production-checklist)
16. [Practice Problems with Complete Solutions](#16-practice-problems-with-complete-solutions)

---

## 1. Introduction & MVT Architecture

Django is a high-level, "batteries-included" Python web framework that encourages rapid development and clean, pragmatic design.

### 1.1 MVT (Model–View–Template) Pattern

- **Model (`models.py`)**: Defines the database schema, relationships, and business-level data logic.
- **View (`views.py`)**: Contains the request-handling logic, queries models, and decides what response (HTML/JSON) to return.
- **Template (`templates/`)**: Presentation layer using Django Template Language (DTL) to render dynamic HTML.
- **URLconf (`urls.py`)**: Acts as the controller/dispatcher mapping URL patterns to views.

```text
Client Request ──► urls.py ──► View (views.py) ◄──► Model (models.py) ◄──► Database
                                    │
                                    ▼
                           Template (.html) ──► HTTP Response
```

### 1.2 Real-Time Scenario
When a user visits `https://shop.example.com/products/42/`:
1. `urls.py` matches `products/<int:pk>/` and calls `product_detail(request, pk=42)`.
2. The view fetches `Product.objects.get(pk=42)` via the Model.
3. The view passes `{"product": product}` to `products/detail.html`.
4. Django renders the HTML and sends an HTTP `200 OK` response.

---

## 2. Project Setup, Settings & Environment Management

### 2.1 Virtual Environment & Project Creation

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install django django-environ psycopg2-binary

django-admin startproject config .
python manage.py startapp catalog
python manage.py migrate
python manage.py runserver
```

### 2.2 Splitting Settings with Environment Variables

Never hardcode `SECRET_KEY`, `DEBUG`, or database credentials.

```python
# config/settings.py
from pathlib import Path
import environ

BASE_DIR = Path(__file__).resolve().parent.parent

env = environ.Env(DEBUG=(bool, False))
environ.Env.read_env(BASE_DIR / ".env")

SECRET_KEY = env("SECRET_KEY")
DEBUG = env("DEBUG")
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS", default=["localhost", "127.0.0.1"])

DATABASES = {
    "default": env.db("DATABASE_URL", default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}")
}

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Local apps
    "catalog",
]
```

**Sample `.env`:**
```env
DEBUG=True
SECRET_KEY=django-insecure-replace-with-a-real-50-char-key
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=postgres://user:pass@localhost:5432/shop_db
```

---

## 3. URL Routing & Request-Response Lifecycle

### 3.1 Root and App-Level URLs

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("catalog/", include("catalog.urls", namespace="catalog")),
]
```

```python
# catalog/urls.py
from django.urls import path
from . import views

app_name = "catalog"

urlpatterns = [
    path("", views.product_list, name="product_list"),
    path("products/<int:pk>/", views.product_detail, name="product_detail"),
    path("products/new/", views.ProductCreateView.as_view(), name="product_create"),
]
```

### 3.2 Real-Time Scenario: Avoiding Hardcoded URLs
If a marketing team asks you to change `/catalog/` to `/store/`, hardcoding `<a href="/catalog/products/5/">` in 30 templates breaks everything. Using `{% url 'catalog:product_detail' product.pk %}` in templates and `reverse("catalog:product_detail", args=[5])` in Python ensures every link updates automatically.

---

## 4. Models, Django ORM & Migrations

### 4.1 Complete E-Commerce Model Example

```python
# catalog/models.py
from django.conf import settings
from django.core.validators import MinValueValidator
from django.db import models
from django.urls import reverse

class Category(models.Model):
    name = models.CharField(max_length=120, unique=True)
    slug = models.SlugField(max_length=140, unique=True)

    class Meta:
        verbose_name_plural = "Categories"
        ordering = ["name"]

    def __str__(self) -> str:
        return self.name


class Product(models.Model):
    category = models.ForeignKey(
        Category, on_delete=models.PROTECT, related_name="products"
    )
    name = models.CharField(max_length=200)
    sku = models.CharField(max_length=50, unique=True)
    price = models.DecimalField(
        max_digits=10, decimal_places=2, validators=[MinValueValidator(0.01)]
    )
    stock = models.PositiveIntegerField(default=0)
    is_active = models.BooleanField(default=True)
    created_by = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.SET_NULL, null=True, blank=True
    )
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["category", "is_active"]),
            models.Index(fields=["sku"]),
        ]

    def __str__(self) -> str:
        return f"{self.name} ({self.sku})"

    def get_absolute_url(self) -> str:
        return reverse("catalog:product_detail", kwargs={"pk": self.pk})

    @property
    def in_stock(self) -> bool:
        return self.stock > 0
```

### 4.2 Essential ORM Queries Cheat Sheet

```python
from django.db.models import Avg, Count, F, Q, Sum
from catalog.models import Product

# Create
p = Product.objects.create(category=cat, name="Laptop", sku="LAP-001", price=999.99, stock=10)

# Filter & Exclude
active_items = Product.objects.filter(is_active=True, price__lte=1000).exclude(stock=0)

# Complex Q objects (OR / NOT)
results = Product.objects.filter(Q(name__icontains="laptop") | Q(sku__startswith="LAP"))

# Atomic update with F expressions (prevents race conditions!)
Product.objects.filter(pk=p.pk, stock__gte=1).update(stock=F("stock") - 1)

# Aggregation & Annotation
stats = Product.objects.aggregate(avg_price=Avg("price"), total_stock=Sum("stock"))
cats_with_counts = Category.objects.annotate(product_count=Count("products"))
```

### 4.3 Migrations Commands

```bash
python manage.py makemigrations
python manage.py showmigrations
python manage.py sqlmigrate catalog 0001
python manage.py migrate
```

### 4.4 Real-Time Scenario: Flash Sale Overselling
Two customers click "Buy Now" when `stock=1`.
- **Bad**: Reading `product.stock`, subtracting 1 in Python, and calling `product.save()` allows both transactions to succeed (`stock` becomes 0, two orders shipped!).
- **Good**: Use an atomic conditional update inside `transaction.atomic()`:
```python
from django.db import transaction
from django.db.models import F

with transaction.atomic():
    updated = Product.objects.filter(pk=product_id, stock__gte=qty).update(
        stock=F("stock") - qty
    )
    if updated == 0:
        raise ValueError("Out of stock")
```

---

## 5. Views (FBVs vs. CBVs) & Generic Views

### 5.1 Function-Based Views (FBV)

```python
# catalog/views.py
from django.shortcuts import get_object_or_404, render
from .models import Product

def product_list(request):
    query = request.GET.get("q", "").strip()
    products = Product.objects.select_related("category").filter(is_active=True)
    if query:
        products = products.filter(name__icontains=query)
    return render(request, "catalog/product_list.html", {"products": products, "query": query})

def product_detail(request, pk: int):
    product = get_object_or_404(
        Product.objects.select_related("category"), pk=pk, is_active=True
    )
    return render(request, "catalog/product_detail.html", {"product": product})
```

### 5.2 Class-Based Views (CBV)

```python
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy
from django.views.generic import CreateView, ListView, UpdateView
from .models import Product

class ProductListView(ListView):
    model = Product
    template_name = "catalog/product_list.html"
    context_object_name = "products"
    paginate_by = 12

    def get_queryset(self):
        return Product.objects.select_related("category").filter(is_active=True)

class ProductCreateView(LoginRequiredMixin, CreateView):
    model = Product
    fields = ["category", "name", "sku", "price", "stock"]
    template_name = "catalog/product_form.html"
    success_url = reverse_lazy("catalog:product_list")

    def form_valid(self, form):
        form.instance.created_by = self.request.user
        return super().form_valid(form)
```

---

## 6. Templates & Template Inheritance

### 6.1 Base Template

```html
<!-- templates/base.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>{% block title %}Shop{% endblock %}</title>
</head>
<body>
  <header>
    <a href="{% url 'catalog:product_list' %}">Home</a>
    {% if user.is_authenticated %}
      <span>Welcome, {{ user.username }}</span>
    {% else %}
      <a href="{% url 'login' %}">Login</a>
    {% endif %}
  </header>

  <main>
    {% if messages %}
      {% for message in messages %}
        <div class="alert alert-{{ message.tags }}">{{ message }}</div>
      {% endfor %}
    {% endif %}
    {% block content %}{% endblock %}
  </main>
</body>
</html>
```

### 6.2 Child Template

```html
<!-- templates/catalog/product_list.html -->
{% extends "base.html" %}

{% block title %}Products{% endblock %}

{% block content %}
  <h1>Product Catalog</h1>
  <form method="get">
    <input type="text" name="q" value="{{ query }}" placeholder="Search products...">
    <button type="submit">Search</button>
  </form>

  <ul>
    {% for product in products %}
      <li>
        <a href="{{ product.get_absolute_url }}">{{ product.name }}</a>
        — ${{ product.price }} ({{ product.category.name }})
      </li>
    {% empty %}
      <li>No products found.</li>
    {% endfor %}
  </ul>
{% endblock %}
```

---

## 7. Forms, ModelForms & Validation

```python
# catalog/forms.py
from django import forms
from .models import Product

class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ["category", "name", "sku", "price", "stock", "is_active"]

    def clean_sku(self):
        sku = self.cleaned_data["sku"].strip().upper()
        if not sku.isalnum() and "-" not in sku:
            raise forms.ValidationError("SKU must contain only alphanumeric characters and hyphens.")
        return sku

    def clean(self):
        cleaned = super().clean()
        price = cleaned.get("price")
        stock = cleaned.get("stock")
        if price is not None and price > 50000 and stock and stock > 100:
            raise forms.ValidationError("High-value items (> $50,000) cannot exceed stock of 100.")
        return cleaned
```

---

## 8. Django Admin Customization

```python
# catalog/admin.py
from django.contrib import admin
from .models import Category, Product

@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ("name", "slug")
    prepopulated_fields = {"slug": ("name",)}

@admin.action(description="Mark selected products as active")
def make_active(modeladmin, request, queryset):
    queryset.update(is_active=True)

@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ("name", "sku", "category", "price", "stock", "is_active")
    list_filter = ("category", "is_active")
    search_fields = ("name", "sku")
    list_editable = ("price", "stock")
    actions = [make_active]
```

---

## 9. Authentication, Authorization & Permissions

```python
# Using decorators for FBVs
from django.contrib.auth.decorators import login_required, permission_required
from django.http import HttpResponse

@login_required
@permission_required("catalog.add_product", raise_exception=True)
def create_special_product(request):
    return HttpResponse("Authorized to create product.")
```

**Real-Time Scenario**: Protecting user-owned resources. Always filter by `owner=request.user` in `get_object_or_404(Order, pk=pk, user=request.user)` to prevent Insecure Direct Object Reference (IDOR) vulnerabilities.

---

## 10. Middleware & Signals

### 10.1 Custom Request Timing Middleware

```python
# catalog/middleware.py
import logging
import time

logger = logging.getLogger(__name__)

class RequestTimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start = time.perf_counter()
        response = self.get_response(request)
        duration_ms = (time.perf_counter() - start) * 1000
        response["X-Response-Time-Ms"] = f"{duration_ms:.2f}"
        logger.info("%s %s took %.2fms", request.method, request.path, duration_ms)
        return response
```

### 10.2 Signals (`post_save`)

```python
# catalog/signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import Product

@receiver(post_save, sender=Product)
def log_new_product(sender, instance, created, **kwargs):
    if created:
        print(f"[SIGNAL] New product created: {instance.name} ({instance.sku})")
```

---

## 11. Django REST Framework (DRF) for APIs

```python
# catalog/api.py
from rest_framework import permissions, serializers, viewsets
from rest_framework.decorators import action
from rest_framework.response import Response
from .models import Product

class ProductSerializer(serializers.ModelSerializer):
    category_name = serializers.ReadOnlyField(source="category.name")

    class Meta:
        model = Product
        fields = ["id", "name", "sku", "price", "stock", "category", "category_name", "is_active"]

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.select_related("category").all()
    serializer_class = ProductSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    search_fields = ["name", "sku"]

    @action(detail=True, methods=["post"])
    def toggle_active(self, request, pk=None):
        product = self.get_object()
        product.is_active = not product.is_active
        product.save(update_fields=["is_active"])
        return Response(self.get_serializer(product).data)
```

---

## 12. Performance Optimization & Caching

1. **Avoid N+1 Queries**:
   - Use `select_related()` for `ForeignKey` / `OneToOneField` (SQL `JOIN`).
   - Use `prefetch_related()` for `ManyToManyField` / reverse `ForeignKey`.
2. **Fetch Only Needed Columns**: `.only("id", "name")` or `.values("id", "name")`.
3. **Database Indexes**: Add `models.Index` on frequently filtered/ordered columns.
4. **Redis Caching**:
```python
from django.core.cache import cache

def get_featured_products():
    key = "featured_products_v1"
    data = cache.get(key)
    if data is None:
        data = list(Product.objects.filter(is_active=True)[:10])
        cache.set(key, data, timeout=300)  # 5 minutes
    return data
```

---

## 13. Security Best Practices

- Keep `DEBUG = False` in production.
- Never use `|safe` on untrusted user input (prevents XSS).
- Always keep `CsrfViewMiddleware` enabled and include `{% csrf_token %}` in POST forms.
- Enable HTTPS security settings in production:
  ```python
  SECURE_SSL_REDIRECT = True
  SESSION_COOKIE_SECURE = True
  CSRF_COOKIE_SECURE = True
  SECURE_HSTS_SECONDS = 31536000
  ```

---

## 14. Testing in Django

```python
# catalog/tests.py
from decimal import Decimal
from django.test import TestCase
from django.urls import reverse
from .models import Category, Product

class ProductModelAndViewTests(TestCase):
    def setUp(self):
        self.category = Category.objects.create(name="Electronics", slug="electronics")
        self.product = Product.objects.create(
            category=self.category,
            name="Mechanical Keyboard",
            sku="KB-100",
            price=Decimal("129.99"),
            stock=15,
        )

    def test_product_str_and_in_stock(self):
        self.assertEqual(str(self.product), "Mechanical Keyboard (KB-100)")
        self.assertTrue(self.product.in_stock)

    def test_product_list_view(self):
        response = self.client.get(reverse("catalog:product_list"))
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "Mechanical Keyboard")

    def test_product_detail_404(self):
        response = self.client.get(reverse("catalog:product_detail", args=[9999]))
        self.assertEqual(response.status_code, 404)
```

---

## 15. Deployment & Production Checklist

- Serve Django with **Gunicorn** (WSGI) or **Uvicorn** (ASGI) behind **Nginx**.
- Run `python manage.py collectstatic --noinput` (or use **WhiteNoise**).
- Run `python manage.py check --deploy` before every release.
- Run database migrations automatically in CI/CD before restarting app workers.

---

## 16. Practice Problems with Complete Solutions

### Problem 1: Blog Post Slug Auto-Generation
**Task**: Create a `Post` model that automatically generates a unique `slug` from its `title` when saved.

**Solution**:
```python
from django.db import models
from django.utils.text import slugify

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(max_length=220, unique=True, blank=True)
    body = models.TextField()

    def save(self, *args, **kwargs):
        if not self.slug:
            base_slug = slugify(self.title)
            slug = base_slug
            counter = 1
            while Post.objects.filter(slug=slug).exclude(pk=self.pk).exists():
                slug = f"{base_slug}-{counter}"
                counter += 1
            self.slug = slug
        super().save(*args, **kwargs)
```

### Problem 2: Custom Manager for Active Published Items
**Task**: Add a custom manager `Product.available.all()` that returns only products with `is_active=True` and `stock > 0`.

**Solution**:
```python
from django.db import models

class AvailableProductManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_active=True, stock__gt=0)

# Inside Product model:
# objects = models.Manager()
# available = AvailableProductManager()
```

### Problem 3: Fix N+1 Query in an Order Summary View
**Task**: A view loops through `Order.objects.all()` and prints `order.customer.name` and every `item.product.name`. Optimize it to execute constant SQL queries.

**Solution**:
```python
orders = (
    Order.objects.select_related("customer")
    .prefetch_related("items__product")
    .all()
)
```

### Problem 4: Custom Permission in DRF
**Task**: Write a DRF permission class allowing anyone to read (`GET`, `HEAD`, `OPTIONS`), but only the object's `owner` to edit or delete.

**Solution**:
```python
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.owner == request.user
```