---
tags:
  - python
  - library
  - django
  - web
created: 2026-05-03
---

# 🎸 Django cơ bản

[[MOC - Học Python|← Trang chủ]]

> [!info] Django là gì?
> Framework "batteries included" — ORM, admin, auth, template, security đều có sẵn. Phù hợp app lớn, đầy đủ.

---

## 📥 Cài đặt

```bash
pip install django
django-admin startproject mysite
cd mysite
python manage.py runserver
```

→ http://127.0.0.1:8000

---

## 🗂️ Cấu trúc

```
mysite/
├── manage.py
├── mysite/             # project package
│   ├── settings.py
│   ├── urls.py         # routing chính
│   ├── wsgi.py
│   └── asgi.py
└── apps/               # nơi đặt các app
```

### Tạo app

```bash
python manage.py startapp blog
```

```
blog/
├── models.py
├── views.py
├── urls.py
├── admin.py
├── apps.py
├── migrations/
└── tests.py
```

Add vào `INSTALLED_APPS` trong `settings.py`:

```python
INSTALLED_APPS = [
    ...
    "blog",
]
```

---

## 🗄️ Model — ORM

```python
# blog/models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey("auth.User", on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_published = models.BooleanField(default=False)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self):
        return self.title
```

### Migrate

```bash
python manage.py makemigrations
python manage.py migrate
```

### ORM queries

```python
# Tạo
post = Post.objects.create(title="Hello", content="...", author=user)

# Đọc
Post.objects.all()
Post.objects.filter(is_published=True)
Post.objects.get(id=1)
Post.objects.first()
Post.objects.count()

# Filter chains
Post.objects.filter(
    is_published=True,
    created_at__gte=last_week,
).exclude(title__icontains="spam").order_by("-created_at")[:10]

# Update
Post.objects.filter(id=1).update(title="New")

# Delete
Post.objects.filter(id=1).delete()

# Aggregation
from django.db.models import Count, Avg
Post.objects.aggregate(Count("id"))
Post.objects.values("author").annotate(count=Count("id"))
```

---

## 🎨 View

### Function-based view

```python
# blog/views.py
from django.shortcuts import render, get_object_or_404

def post_list(request):
    posts = Post.objects.filter(is_published=True)
    return render(request, "blog/post_list.html", {"posts": posts})

def post_detail(request, pk):
    post = get_object_or_404(Post, pk=pk)
    return render(request, "blog/post_detail.html", {"post": post})
```

### Class-based view

```python
from django.views.generic import ListView, DetailView

class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    paginate_by = 10

class PostDetailView(DetailView):
    model = Post
    template_name = "blog/post_detail.html"
```

---

## 🛣️ URL

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = "blog"

urlpatterns = [
    path("", views.post_list, name="list"),
    path("<int:pk>/", views.post_detail, name="detail"),
]
```

```python
# mysite/urls.py
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("blog/", include("blog.urls")),
]
```

---

## 🖼️ Template

```html
<!-- templates/blog/post_list.html -->
{% extends "base.html" %}

{% block content %}
<h1>Bài viết</h1>
<ul>
  {% for post in posts %}
    <li>
      <a href="{% url 'blog:detail' post.pk %}">{{ post.title }}</a>
      bởi {{ post.author.username }}
      vào {{ post.created_at|date:"d/m/Y" }}
    </li>
  {% empty %}
    <li>Chưa có bài viết nào</li>
  {% endfor %}
</ul>
{% endblock %}
```

---

## 👤 Admin

```python
# blog/admin.py
from django.contrib import admin
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "author", "created_at", "is_published"]
    list_filter = ["is_published", "created_at"]
    search_fields = ["title", "content"]
```

```bash
python manage.py createsuperuser
```

→ http://localhost:8000/admin

---

## 📝 Form

```python
# blog/forms.py
from django import forms
from .models import Post

class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "content", "is_published"]

# views.py
def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            return redirect("blog:list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

---

## 🔐 Auth

```python
# Built-in auth views
from django.contrib.auth import views as auth_views

urlpatterns = [
    path("login/", auth_views.LoginView.as_view(), name="login"),
    path("logout/", auth_views.LogoutView.as_view(), name="logout"),
]

# Decorator yêu cầu login
from django.contrib.auth.decorators import login_required

@login_required
def my_view(request):
    return render(request, "...")

# Class-based
from django.contrib.auth.mixins import LoginRequiredMixin

class MyView(LoginRequiredMixin, ListView):
    ...
```

---

## 🌐 Django REST Framework (DRF)

```bash
pip install djangorestframework
```

```python
# serializers.py
from rest_framework import serializers
from .models import Post

class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ["id", "title", "content", "created_at"]

# views.py
from rest_framework import viewsets

class PostViewSet(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer

# urls.py
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register("posts", PostViewSet)

urlpatterns = [
    path("api/", include(router.urls)),
]
```

→ Tự động có CRUD endpoint REST + Browsable API.

---

## 🆚 FastAPI vs Django

| | FastAPI | Django |
|---|---|---|
| Mục đích | API thuần | Full-stack web |
| ORM | Không (dùng SQLAlchemy) | Có sẵn |
| Admin UI | Không | Có sẵn |
| Tốc độ | Nhanh hơn | Trung bình |
| Async | Native | Hỗ trợ một phần |
| Học | Nhanh | Lâu hơn |

→ Chi tiết: [[FastAPI]]

---

## 💪 Bài tập

1. Blog CRUD đầy đủ với auth.
2. API REST cho todo app.
3. E-commerce: product, cart, order.
4. Forum với comment lồng nhau.

---

## 🔗 Liên kết

- [[FastAPI]]
- [[Type Hints]]

#python #django #web
