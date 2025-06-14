## Requirements

- Python 3.8+
- Django 3.2+
- Google API Client Library for Python
- Django REST Framework
- PostgreSQL database

---

## Installation

1. **Clone the repository:**

   ```sh
   git clone https://github.com/yourusername/automated-job-tracker.git
   cd automated-job-tracker
   ```

2. **Create and activate a virtual environment:**

   ```sh
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install the required packages:**

   ```sh
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**

   Create a `.env` file in the project root with the following content (already provided in your repo):

   ```properties
   # Django setting secret keys
   SECRET_KEY="your-django-secret-key"

   # AWS PostgreSQL Backend Configuration
   DB_ENGINE=django.db.backends.postgresql_psycopg2
   DB_NAME=postgres
   DB_USER=postgres
   DB_PASSWORD=your-db-password
   DB_HOST=your-db-host.amazonaws.com
   DB_PORT=5432

   # Google Cloud API Credentials
   GOOGLE_API_CLIENT_ID="your-google-client-id"
   GOOGLE_API_PROJECT_ID="your-google-project-id"
   GOOGLE_API_AUTH_URI="https://accounts.google.com/o/oauth2/auth"
   GOOGLE_API_TOKEN_URI="https://oauth2.googleapis.com/token"
   GOOGLE_API_AUTH_PROVIDER_X509_CERT_URL="https://www.googleapis.com/oauth2/v1/certs"
   GOOGLE_API_CLIENT_SECRET="your-google-client-secret"
   GOOGLE_API_REDIRECT_URI="http://localhost"

   # OpenAI API Key
   OPENAI_API_KEY="your-openai-api-key"
   ```

   > **Note:** Do not commit your [.env](http://_vscodecontentref_/0) file to version control.

5. **Google API Setup:**

   - Create a project in the [Google Cloud Console](https://console.cloud.google.com/).
   - Enable the Gmail API for the project.
   - Create OAuth 2.0 credentials and copy the values into your [.env](http://_vscodecontentref_/1) file as shown above.
   - The application will automatically generate [credentials.json](http://_vscodecontentref_/2) from your [.env](http://_vscodecontentref_/3) file if it does not exist.

6. **Run Django migrations:**

   ```sh
   python manage.py makemigrations
   python manage.py migrate
   ```

7. **Create a superuser for the Django admin interface:**

   ```sh
   python manage.py createsuperuser
   ```

8. **Start the Django development server:**

   ```sh
   python manage.py runserver
   ```

9. **Access the application:**
   - Go to [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) and log in with your superuser account.
