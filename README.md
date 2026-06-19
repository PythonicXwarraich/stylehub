## AI-Powered Fashion E-Commerce Platform

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.1.5-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactjs.org/)
[![Flutter](https://img.shields.io/badge/Flutter-3.13-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

## 📖 Overview

**StyleHub** is an innovative AI-driven fashion e‑commerce platform that transforms online shopping by offering **personalized apparel design, AI-based recommendations, and a collaborative user-admin partnership model**.  
It empowers users to customize dresses, create new designs, and even launch their own collections with profit‑sharing options.

### 🚀 Key Features

- **AI‑Powered Recommendations** – Suggest dress designs based on body type, skin tone, height, and event type.
- **Design Customization** – Upload images, modify colors/patterns, or create entirely new designs using interactive tools.
- **User‑Admin Partnership** – Users can submit designs for free use, private use, or profit‑sharing; admins manage approvals, production, and sales tracking.
- **Seamless Order Management** – Add to cart, secure checkout, order tracking, and history.
- **Real‑time Support** – Integrated chat for customer queries and admin assistance.
- **Admin Dashboard** – Manage inventory, designs, orders, and user collaborations efficiently.
- **Cross‑Platform** – Android app (Flutter) and Web admin dashboard (React + Django).

---

## 🛠️ Technology Stack

### Backend & AI
- **Python 3.10+** – Core logic and AI integration.
- **Django 5.1.5** – Backend framework with built‑in admin and ORM.
- **OpenAI API** – For AI recommendation engine and chatbot training.
- **SQLite3 / PostgreSQL** – Database for user profiles, designs, orders.

### Frontend (Mobile)
- **Flutter** – Cross‑platform mobile application (Android/iOS).
- **XML** – UI layouts for Android (native components).

### Frontend (Web Admin)
- **React** – Dynamic, responsive admin dashboard.
- **HTML5, CSS3, Tailwind CSS** – Styling and layout.

### Tools & Libraries
- **Android Studio** – Android development IDE.
- **Postman** – API testing.
- **Git** – Version control.

---

## 🏗️ System Architecture

The platform follows a **modular design** with clear separation of concerns:

```plaintext
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                      │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────┐
│  │  Mobile App   │  │  Web Dashboard│  │  Admin Panel      │
│  │  (Flutter)    │  │  (React)      │  │  (Django Admin)   │
│  └───────────────┘  └───────────────┘  └───────────────────┘
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Business Logic Layer                     │
│  ┌─────────────────────────────────────────────────────────┐│
│  │  • User Management       • Design Customization         ││
│  │  • AI Recommendation     • Order Processing             ││
│  │  • Partnership Manager   • Payment Integration          ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       Data Layer                             │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────┐
│  │  SQLite/PostgreSQL   │  Cloud Storage  │  External APIs  │
│  │  (User/Order Data)   │  (Design Images)│  (OpenAI, etc.) │
│  └──────────────────────┘  └──────────────┘  └──────────────┘│
└─────────────────────────────────────────────────────────────┘
📋 Functional Modules
Module	Description
Authentication	User registration (normal/privileged), login, password reset, profile management.
Design Management	Browse, search, filter designs; upload images; customize colors, patterns, sizes.
AI Recommendations	Collect user attributes (height, skin tone, event type) and suggest matching designs.
Shopping Cart & Orders	Add/remove items, place orders, track status, view order history.
Partnership	Submit designs for profit‑sharing, private use, or free public use; track sales and earnings.
Admin Dashboard	Manage inventory, approve designs, handle user queries, monitor orders.
Customer Support	Real‑time chat for user assistance and issue resolution.
🔧 Installation & Setup
Prerequisites
Python 3.10+

Node.js (for React frontend)

Flutter SDK (for mobile app)

Android Studio (optional)

Git

Clone the Repository
bash
git clone https://github.com/yourusername/stylehub.git
cd stylehub
Backend Setup (Django)
bash
# Create virtual environment
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Apply migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser (admin)
python manage.py createsuperuser

# Run development server
python manage.py runserver
Frontend (Web Admin - React)
bash
cd frontend
npm install
npm start
Mobile App (Flutter)
bash
cd mobile_app
flutter pub get
flutter run
Environment Variables
Create a .env file in the project root with:

env
SECRET_KEY=your_django_secret_key
OPENAI_API_KEY=your_openai_api_key
DEBUG=True
DB_NAME=stylehub_db
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
📱 Usage
Register as a normal user or as a privileged designer.

Browse the design catalog – filter by gender, price, color, or style.

Customize a design – adjust colours, upload images, or create from scratch.

Get AI Suggestions – enter your body type, skin tone, and event to receive personalized recommendations.

Place an Order – add items to cart, proceed to checkout, and confirm payment.

Track Your Order – view real‑time status and history.

Submit Your Own Design – choose a partnership model (free, private, or profit‑sharing) and monitor its performance.

Admin – manage inventory, approve designs, and handle user communications.

🧪 Testing
The project includes comprehensive test documentation based on IEEE 829‑1998 standard.

Run Tests
bash
python manage.py test
Test Artifacts
Test Plan

Test Design Specification

Test Case Specification

Test Procedure Specification

Test Logs and Incident Reports

Test Summary Report

📸 Screenshots
Add your actual screenshots here. Place images in a screenshots/ folder and reference them.

Dashboard	Design Customization
https://screenshots/dashboard.png	https://screenshots/customization.png
AI Recommendations	Order Tracking
https://screenshots/ai_recommendations.png	https://screenshots/order_tracking.png
🛣️ Roadmap
Phase 1 – Core platform (auth, design browsing, basic customization, admin panel) (completed).

Phase 2 – AI recommendation engine, advanced design tools, real‑time chat (completed).

Phase 3 – Partnership features, profit‑sharing, analytics dashboard (completed).

Phase 4 – Mobile app release, multi‑language support, payment gateway expansion (future).
