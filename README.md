# django-auth-blog-system
A Django-based blog application with user authentication (register/login) and CRUD functionality for blog posts.


# Django Blog Application

This is a simple and clean blog application built with Django. It allows users to register, log in, and manage their own blog posts. The project focuses on implementing authentication and full CRUD functionality in a practical way.

---

##  What This Project Does

* Users can create an account and log in
* Logged-in users can create blog posts
* Users can edit or delete only their own posts
* Images can be uploaded with blog posts
* Clean and simple interface for easy use

---

##  Tech Stack

* **Backend:** Django (Python)
* **Frontend:** HTML, CSS, Bootstrap
* **Database:** SQLite
* **Media Handling:** Pillow

---

##  Project Structure (Overview)

```

django-blog-app/
│── Base_App/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   └── urls.py
│
│── templates/
│── static/
│── media/
│── manage.py

```

---

##  How to Run This Project

1. **Clone the repository**

```

git clone https://github.com/bhatnagardip-spec/django-blog-app.git

```

2. **Go into the project folder**

```

cd django-blog-app

```

3. **(Optional) Create a virtual environment**

```

python -m venv venv
venv\Scripts\activate   (Windows)

```

4. **Install dependencies**

```

pip install -r requirements.txt

```

5. **Apply migrations**

```

python manage.py migrate

```

6. **Run the server**

```

python manage.py runserver

```

7. **Open in browser**

```

http://127.0.0.1:8000/

```

---

##  Authentication

This project uses Django’s built-in authentication system:

* Register a new account
* Log in using username and password
* Only authenticated users can create, edit, or delete posts

---


## 📌 Future Improvements

* Add comment system
* Add like/dislike feature
* Improve UI design
* Add search functionality

---

##  requirements.txt

If not already included, you can use:

```

Django>=4.0
Pillow

```

---

##  Author

**Dipanshi Bhatnagar**

---

##  Final Note

This project is a good example of how to implement authentication and CRUD operations in Django.
If you found it useful, feel free to give it a ⭐ on GitHub!

```

