# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 5/12/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

### studentapp/models.py
```python
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```

### studentapp/views.py
```python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student


# READ - show all students
def home(request):
    students = Student.objects.all().order_by('id')
    return render(request, 'home.html', {'students': students})


# CREATE - add a new student
def add(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            email=request.POST['email'],
        )
    return redirect('home')


# UPDATE - modify an existing student
def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()
        return redirect('home')
    return render(request, 'update.html', {'student': student})


# DELETE - remove a student
def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.delete()
    return redirect('home')
```

### crudproject/urls.py
```python
from django.contrib import admin
from django.urls import path
from studentapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]
```

### studentapp/admin.py
```python
from django.contrib import admin
from .models import Student

admin.site.register(Student)
```

### studentapp/templates/home.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD</title>
</head>
<body>
    <h1>Student Records</h1>

    <h3>Add Student</h3>
    <form method="post" action="{% url 'add' %}">
        {% csrf_token %}
        Name: <input type="text" name="name" required><br>
        Email: <input type="email" name="email" required><br>
        <button type="submit">Add</button>
    </form>

    <h3>All Students</h3>
    <table border="1" cellpadding="4">
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Actions</th>
        </tr>
        {% for s in students %}
        <tr>
            <td>{{ s.id }}</td>
            <td>{{ s.name }}</td>
            <td>{{ s.email }}</td>
            <td>
                <a href="{% url 'update' s.id %}">Update</a>
                <form method="post" action="{% url 'delete' s.id %}" style="display:inline">
                    {% csrf_token %}
                    <button type="submit" onclick="return confirm('Delete this student?')">Delete</button>
                </form>
            </td>
        </tr>
        {% empty %}
        <tr><td colspan="4">No students yet.</td></tr>
        {% endfor %}
    </table>
</body>
</html>
```

### studentapp/templates/update.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Update Student</title>
</head>
<body>
    <h1>Update Student</h1>
    <form method="post">
        {% csrf_token %}
        Name: <input type="text" name="name" value="{{ student.name }}" required><br>
        Email: <input type="email" name="email" value="{{ student.email }}" required><br>
        <button type="submit">Update</button>
        <a href="{% url 'home' %}">Cancel</a>
    </form>
</body>
</html>
```

## OUTPUT
<img width="1902" height="972" alt="Screenshot 2026-12-17 215350" src="https://github.com/user-attachments/assets/cab990d0-5b3d-4742-9908-ffbd3dec6f84" />

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.
