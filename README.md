# Smart FAQ + Lead Capture

## **Learning Objective**

By the end of this lesson, you will be able to:

* Build a Django form that accepts user input and calls a third-party API (Eden AI).
* Pass data from the view to a template and conditionally display different UI sections.
* Implement fallback logic to collect user information if the AI can’t answer.

---

## **About**

In this project, we’ll build a one-page **AI-powered FAQ** for a fictional local business called **Oasis Salon**.

The app will:

* Answer customer questions using Eden AI.
* If the AI can’t answer, display a **lead capture form** asking for name and email.
* Store or send the lead to the business.

This is a common feature request for local businesses and teaches **real-world Django skills**:
form handling, API integration, and conditional rendering.


| Step                              | Time   |
| --------------------------------- | ------ |
| Intro to project & business value | 5 min  |
| Project setup & basic form        | 10 min |
| API call integration              | 15 min |
| Fallback lead capture             | 15 min |
| Review & optional extensions      | 10 min |


---

## **Setup**

**1. Create Project & App**

```bash
django-admin startproject smartfaq
cd smartfaq
python manage.py startapp faq
```

**2. Install Dependencies**

```bash
pip install requests python-dotenv
```

**3. Add `faq` to `INSTALLED_APPS`** in `smartfaq/settings.py`:

```python
INSTALLED_APPS = [
    ...
    'faq',
]
```

**4. Create `.env` File**

```bash
touch .env
```

Add:

```
EDENAI_API_KEY=your_api_key_here
```

**5. Update `urls.py`**

```python
from django.contrib import admin
from django.urls import path
from faq import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('ask', views.ask, name='ask'),
    path('lead', views.lead, name='lead'),
]
```

**6. Create `templates/` folder in `faq`**
Inside, make:

```
base.html
home.html
thanks.html
```

---

## **Concepts**

### **1. Handling Forms in Django**

* We use `<form method="POST">` and `{% csrf_token %}` to submit data securely.
* `request.POST.get('fieldname')` gets form input.

### **2. CSRF Protection**

* Django requires a CSRF token for POST requests.
* Always add `{% csrf_token %}` inside your `<form>`.

### **3. Calling an External API**

* Use the `requests` library.
* Pass headers and JSON payload.
* Parse the JSON response.

### **4. Conditional Rendering in Templates**

* `{% if variable %} ... {% endif %}` lets us show/hide parts of the page.
* We’ll use this to decide between showing the AI answer or the lead capture form.

---

## **Microlesson 1 — The Home Page Form**

**`views.py`**

```python
from django.shortcuts import render
from django.views.decorators.csrf import csrf_protect

@csrf_protect
def home(request):
    return render(request, "home.html")
```

**`home.html`**

```html
{% extends "base.html" %}
{% block content %}
<form method="POST" action="/ask">
  {% csrf_token %}
  <input name="question" class="form-control mb-2"
         placeholder="Ask about hours, pricing, etc." required>
  <button class="btn btn-primary">Ask</button>
</form>
{% endblock %}
```

---

## **Microlesson 2 — Calling Eden AI**

**`views.py`**

```python
import os, requests
from dotenv import load_dotenv
load_dotenv()

EDEN_KEY = os.getenv("EDENAI_API_KEY")

@csrf_protect
def ask(request):
    q = request.POST.get("question", "").strip()
    tone = "friendly, concise, accurate"
    biz_context = """Business: Oasis Salon, Hours: 10–6 M–Sat, Address: 123 Main St,
Services: Cut, Color, Blowout. Phone: (555) 123-4567. Policies: 24h cancelation."""
    payload = {
      "providers": "openai",
      "text": f"Answer as {tone}. Use only this info if relevant:\n{biz_context}\nUser: {q}"
    }
    r = requests.post(
      "https://api.edenai.run/v2/text/generation",
      headers={"Authorization": f"Bearer {EDEN_KEY}"},
      json=payload, timeout=15
    )
    answer = r.json()["openai"]["generated_text"][:800]

    if "not sure" in answer.lower() or len(answer) < 30:
        return render(request, "home.html", {"fallback": True, "question": q})
    return render(request, "home.html", {"answer": answer, "question": q})
```

---

## **Microlesson 3 — Fallback Lead Capture**

In `home.html`, after the main form:

```html
{% if answer %}
<div class="card mt-3 p-3">
  <h5>Answer</h5>
  <p>{{ answer }}</p>
</div>
{% endif %}

{% if fallback %}
<div class="card mt-3 p-3">
  <h5>We’ll get back to you</h5>
  <form method="POST" action="/lead">
    {% csrf_token %}
    <input type="hidden" name="question" value="{{ question }}">
    <input name="name" class="form-control mb-2" placeholder="Your name" required>
    <input name="email" class="form-control mb-2" placeholder="Email" required>
    <button class="btn btn-success">Send</button>
  </form>
</div>
{% endif %}
```

---

## **Microlesson 4 — Handling Leads (Optional)**

**`models.py`**

```python
from django.db import models

class Lead(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    question = models.TextField()
    answer = models.TextField(blank=True)
    confidence = models.FloatField(null=True, blank=True)
```

**`views.py`**

```python
from .models import Lead
from django.shortcuts import redirect

@csrf_protect
def lead(request):
    Lead.objects.create(
        name=request.POST.get("name"),
        email=request.POST.get("email"),
        question=request.POST.get("question")
    )
    return redirect("thanks")
```

---

## **Microlesson 5 — Thanks Page**

**`thanks.html`**

```html
{% extends "base.html" %}
{% block content %}
<div class="alert alert-success mt-3">
  Thanks! We’ll reply to your question soon.
</div>
{% endblock %}
```

---

## **Optional Extensions**

* Send lead via `send_mail()` to the owner.
* Show unanswered questions in `/admin/`.
* Add basic styling with Bootstrap cards.

