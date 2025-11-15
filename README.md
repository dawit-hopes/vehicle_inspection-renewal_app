

# Vehicle Inspection & Renewal System

## Overview
This project is a **Django-based backend system** that allows vehicle owners in Ethiopia to easily manage and renew their vehicle inspection documents. It automates the renewal workflow, sends reminder notifications before deadlines, and generates updated PDF documents after successful renewals.

## Features
- **User Management** – Secure registration and authentication.
- **Document Renewal** – Submit and renew inspection documents via a simple API.
- **Automated Reminders** – Sends notifications when renewal deadlines are approaching.
- **PDF Generation** – Generates official PDF documents automatically after renewal.
- **Admin Dashboard** – Manage users, vehicles, renewals, and reminders.

## Technologies Used
- **Django** / **Django REST Framework**
- **Celery** (for scheduled reminders)
- **Redis or RabbitMQ** (as message broker)
- **PostgreSQL**
- **ReportLab or WeasyPrint** (for PDF generation)

## Project Aim
To modernize and digitize Ethiopia’s vehicle inspection renewal process by providing a fast, reliable, and automated backend system for document management and reminders.

## Getting Started

### 1. Clone the repository  
```bash
git clone https://github.com/dawit-hopes/vehicle_inspection-renewal_app.git
cd vehicle_inspection-renewal_app
````

### 2. Create & activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

---
