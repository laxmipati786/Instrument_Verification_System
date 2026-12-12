
Online Verification System for Weighing and Measuring Instruments

A full-stack Django web application developed for INT253: Web Development in Python using Django.
This system digitizes the end-to-end verification workflow for commercial weighing and measuring instruments:
• Shopkeepers register instruments, upload compliance documents, pay fees, and track applications.
• Inspection Officers review submissions, schedule site visits, log calibration readings, and issue digital certificates.
• Public Users verify certificate authenticity via a public lookup page or QR code.
• Administrators oversee users, instrument categories, and analytical reports.

🛠️ Tech Stack

• Backend: Python 3.10+, Django (ORM, Auth, Admin, Sessions)
• Database: SQLite (Default), MySQL / PostgreSQL ready
• Frontend: HTML5, CSS3, Django Template Language (DTL)
• Utilities: ReportLab / QR Code generation for PDF certificates, CSV export

🚀 Quick Start & Installation


Prerequisites

Ensure Python 3.10 or newer is installed (python --version or python3 --version).

1. Navigate to the Project Directory

Unzip the archive and open your terminal inside the root folder (where manage.py is located).

2. Set Up a Virtual Environment

• Windows (Command Prompt / PowerShell):bash
python -m venv venv
venv\Scripts\activate
Use code with caution.
• macOS / Linux:bash
python3 -m venv venv
source venv/bin/activate
Use code with caution.

3. Install Dependencies

bash
pip install -r requirements.txt
Use code with caution.

4. Initialize the Database

Generate and apply database migrations to create db.sqlite3:
bash
python manage.py makemigrations accounts instruments verification
python manage.py migrate
Use code with caution.

5. Load Demo Data (Recommended)

Populate the database with sample categories, user groups, instruments, applications, and default accounts:
bash
python manage.py load_demo_data
Use code with caution.
Default Demo Credentials:

Role	Username	Password
Administrator	admin	admin123
Inspection Officer	officer1	officer123
Shopkeeper	shop1	shop123

(Optional: Run python manage.py createsuperuser to create a custom admin account.)

6. Run the Development Server

bash
python manage.py runserver
Use code with caution.
• Main Application: http://127.0.0.1:8000/
• Django Admin Panel: http://127.0.0.1:8000/admin/
• Run Unit Tests: python manage.py test

🔄 End-to-End Workflow Walkthrough (~5 Minutes)

1. Apply (Shopkeeper): Log in as shop1. Navigate to Instruments, select the pre-loaded Avery Scale (or add a new instrument), and click Apply for verification. Upload any small PDF, JPG, or PNG file and complete the simulated payment.
2. Inspect & Approve (Officer): Log out and sign in as officer1. Open the pending application, click Start review, Schedule inspection, and Enter inspection results.
	• Note: Readings within permissible error limits allow Approval (auto-generating a certificate); out-of-range readings restrict the action to Rejection.
3. Download Certificate (Shopkeeper): Log back in as shop1, open the approved application, and download the Certificate PDF featuring an embedded QR code.
4. Public Verification (Guest): Log out completely. Visit Check a certificate from the navigation bar and enter the certificate number from the PDF to verify its live status.
5. Analytics (Administrator): Log in as admin and open Reports to view system metrics and export data to CSV.

✨ Key Features & Status Flow


Role Capabilities

• Shopkeeper: Account registration, instrument CRUD with search/filtering, document upload with file-type/size validation, simulated fee payment, application resubmission without double-charging, PDF certificate downloads, and renewal alerts.
• Inspection Officer: Role-protected dashboard, application review queue, secure document viewer, inspection scheduling/rescheduling, error-limit validation on readings, and approval/rejection workflows.
• Administrator: Summary dashboard (application counts & revenue), exportable CSV reports (by status, category, and monthly issuance), and full Django Admin access.
• System Extras: Public certificate verification portal, QR-coded PDF generation, in-app & console email notifications, custom HTTP error pages (403, 404, 500), pagination, and automated test suites.

Application Lifecycle

Show Code
Download diagram SVG

📁 Project Structure

Show Code
Download diagram SVG

📚 INT253 Syllabus Mapping


Unit	Syllabus Topic	Implementation Reference
Unit I	Project/App Structure & manage.py	verification_system/settings.py, accounts/, instruments/, verification/
Unit II	URL Routing, Views & HTTP Responses	*/urls.py (<int:pk>, <str:number>), @require_POST, FileResponse (PDF/CSV)
Unit II	Custom Error Handling	handler403/404/500 in verification_system/urls.py, templates/404.html
Unit III	Templates, DTL Tags & Inheritance	{% extends 'base.html' %}, {% for %}, {% if %}, {% url %} across templates/
Unit III	Debugging & Unit Testing	DEBUG = True tracebacks; tests.py inside each app
Unit IV	Forms, Validation & CSRF	*/forms.py (clean_* validators), GET search forms, {% csrf_token %}
Unit IV	Post/Redirect/Get Pattern	All state-changing POST views conclude with redirect(...)
Unit V	Models, ORM & Migrations	*/models.py (ForeignKey relationships), makemigrations / migrate
Unit V	Django Admin & Permissions	*/admin.py, group & permission seeding in load_demo_data.py
Unit VI	Cookies & Sessions	last_visit cookie & recent_instruments session in dashboard/detail views
Unit VI	Authentication & Access Control	LoginView, LogoutView, @login_required, custom @role_required decorator

Quick ORM Shell Test:
bash
python manage.py shell
>>> from verification.models import Application
>>> Application.objects.filter(status="submitted").count()
>>> Application.objects.select_related("instrument").first()
Use code with caution.

⚙️ Configuration & Production Notes

• Switching to MySQL / PostgreSQL: Open verification_system/settings.py, uncomment the DATABASES block provided for MySQL, create an empty database (CREATE DATABASE verification_db;), install mysqlclient or psycopg2-binary, and re-run migrate and load_demo_data.
• Document Security: Uploaded files reside in media/documents/ and are served exclusively through an authenticated view restricted to the applicant and inspection officers.
• Previewing Custom Error Pages: Set DEBUG = False and ALLOWED_HOSTS = ["127.0.0.1", "localhost"] in settings.py, then run python manage.py runserver --insecure.
• Deployment Checklist: Generate a new SECRET_KEY, set DEBUG = False, configure ALLOWED_HOSTS, and integrate a live payment gateway (e.g., Razorpay) in place of the simulated pay view.

Troubleshooting


Issue	Solution
No module named django	Activate your virtual environment and run pip install -r requirements.txt
no such table error	Run python manage.py migrate
Port already in use	Start the server on a different port: python manage.py runserver 8080
Forgot demo password	Reset via CLI: python manage.py changepassword admin
