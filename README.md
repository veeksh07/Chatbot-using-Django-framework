#  Django Chatbot

A chatbot application built with the **Django framework**, providing an interactive conversational interface.  
This project demonstrates how to integrate a chatbot into a Django web application with support for APIs, UI, and NLP logic.

---

## Features
- AI/NLP-powered chatbot logic  
- Web-based chat interface using Django templates  
- REST API for chatbot communication  
- Modular Django app structure (easy to extend)  
- SQLite (default) or PostgreSQL database support  
- Simple, responsive UI (Bootstrap/Tailwind ready)  

---

##  Tech Stack
- [Django](https://www.djangoproject.com/) (Backend Framework)  
- [Python 3.x](https://www.python.org/)  
- HTML, CSS, JavaScript (Frontend)  
- SQLite/PostgreSQL (Database)  

---

## Project Structure
```
chatbot/
│── chatbot/              # Project settings
│── chat/                 # Chat app with views, models, urls
│   ├── templates/chat/   # HTML templates
│   ├── static/chat/      # CSS/JS files
│── manage.py             # Django management script
│── requirements.txt      # Dependencies
│── README.md             # Project documentation
```

---

## Installation & Setup

### Clone the Repository
```bash
git clone https://github.com/your-username/django-chatbot.git
cd django-chatbot
```

### Create & Activate Virtual Environment
```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

###  Install Dependencies
```bash
pip install -r requirements.txt
```

### Apply Migrations
```bash
python manage.py migrate
```

### Run Development Server
```bash
python manage.py runserver
```
Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

---

## Usage
- Open the chat interface in your browser.  
- Type a message in the input box.  
- The chatbot responds instantly using the backend logic.  

---

## Example Code Snippet
```python
# chat/views.py
from django.http import JsonResponse
from django.shortcuts import render

def chat_view(request):
    return render(request, "chat/chat.html")

def get_response(request):
    user_message = request.GET.get("message")
    response = f"You said: {user_message}"  # Replace with NLP/AI logic
    return JsonResponse({"response": response})
```

---

## Testing
Run tests with:
```bash
python manage.py test
```

---  
Feel free to use and modify it for your own chatbot projects.
Contact bnveekshitha@gmail.com for more information.
