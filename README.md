# Healthcare Backend API

## Project Overview

The Healthcare Backend API is a RESTful web application developed using Django, Django REST Framework, and PostgreSQL. It provides secure user authentication and APIs to manage patients, doctors, and patient-doctor relationships.

## Technologies Used

- Python
- Django
- Django REST Framework (DRF)
- PostgreSQL
- JWT Authentication
- Postman
- Git and GitHub

## Features

### 1. User Authentication
- User registration
- User login
- JWT-based authentication
- Secure password hashing

### 2. Patient Management
- Create a new patient
- Retrieve all patients
- Retrieve patient details
- Update patient information
- Delete patient records

### 3. Doctor Management
- Add new doctors
- Retrieve all doctors
- Retrieve doctor details
- Update doctor information
- Delete doctor records

### 4. Patient-Doctor Mapping
- Assign doctors to patients
- Retrieve all patient-doctor mappings
- Retrieve doctors assigned to a specific patient
- Delete patient-doctor mappings

## Project Structure

```text
healthcare_backend/
│
├── accounts/
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
├── patients/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
├── doctors/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
├── mappings/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
├── healthcare_backend/
│   ├── settings.py
│   └── urls.py
│
├── manage.py
├── requirements.txt
├── README.md
└── .gitignore
```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register/` | Register a new user |
| POST | `/api/auth/login/` | Login and obtain JWT tokens |

### Patients

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/patients/` | Create a patient |
| GET | `/api/patients/` | Retrieve patients |
| GET | `/api/patients/<id>/` | Retrieve patient details |
| PUT | `/api/patients/<id>/` | Update patient |
| DELETE | `/api/patients/<id>/` | Delete patient |

### Doctors

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/doctors/` | Create a doctor |
| GET | `/api/doctors/` | Retrieve doctors |
| GET | `/api/doctors/<id>/` | Retrieve doctor details |
| PUT | `/api/doctors/<id>/` | Update doctor |
| DELETE | `/api/doctors/<id>/` | Delete doctor |

### Patient-Doctor Mappings

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/mappings/` | Assign a doctor to a patient |
| GET | `/api/mappings/` | Retrieve all mappings |
| GET | `/api/mappings/patient/<patient_id>/` | Get doctors assigned to a patient |
| DELETE | `/api/mappings/<id>/` | Delete a mapping |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/saigrishma21/healthcare-backend.git
cd healthcare-backend
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

Windows:

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following configuration:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True
DB_NAME=healthcare_db
DB_USER=postgres
DB_PASSWORD=your_database_password
DB_HOST=127.0.0.1
DB_PORT=5432
```

Replace the example values with your local configuration. Never upload your `.env` file to GitHub.

### 6. Run Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Start the Development Server

```bash
python manage.py runserver
```

The application will be available at:

`http://127.0.0.1:8000/`

## Authentication

Protected API endpoints require JWT authentication.

First, register and log in to obtain an access token.

Include the token in the Authorization header:

```text
Authorization: Bearer <access_token>
```

## API Testing

The APIs were tested using Postman, including:

- User registration and login
- JWT authentication
- Patient CRUD operations
- Doctor CRUD operations
- Patient-doctor assignment
- Retrieving patient-doctor mappings
- Deleting mappings

## Database

PostgreSQL is used as the relational database to store:

- User information
- Patient records
- Doctor records
- Patient-doctor relationships

## Author

**Bobbala Ramannagari Sai Grishma**

B.Tech Computer Science and Engineering  
2026 Graduate

## GitHub Repository

https://github.com/saigrishma21/healthcare-backend
