# Bucket POC - Full Stack Application

A full-stack web application built with Django (backend) and Next.js (frontend) for managing knowledge buckets with user authentication and data submission/retrieval capabilities.

## Features

- **User Authentication**: Registration, login, and password reset
- **Bucket Management**: Create and manage knowledge buckets with attributes
- **Info Submission**: Submit data to selected buckets
- **Data Retrieval**: Query and retrieve data from buckets
- **Responsive Design**: Mobile-first design with Tailwind CSS

## Tech Stack

### Frontend
- **Next.js 14+** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling framework
- **Shadcn/ui** - UI component library
- **Axios** - HTTP client for API requests

### Backend
- **Django 4.2+** - Python web framework
- **Django REST Framework** - API development
- **PostgreSQL** - Database
- **JWT Authentication** - Stateless authentication
- **psycopg2** - PostgreSQL adapter

## Project Structure

\`\`\`
bucket-poc/
├── frontend/                 # Next.js application
│   ├── app/                 # App router pages
│   ├── components/          # React components
│   ├── lib/                 # Utilities and configurations
│   └── types/               # TypeScript type definitions
├── backend/                 # Django application
│   ├── bucket_poc/          # Django project settings
│   ├── apps/                # Django applications
│   │   ├── authentication/ # User auth app
│   │   ├── buckets/        # Bucket management app
│   │   └── submissions/    # Data submission app
│   ├── requirements.txt     # Python dependencies
│   └── manage.py           # Django management script
└── README.md               # This file
\`\`\`

## Local Development Setup

### Prerequisites

- **Node.js 18+** and npm/yarn
- **Python 3.9+** and pip
- **PostgreSQL 12+**
- **Git**

### Backend Setup (Django)

1. **Clone the repository**
   \`\`\`bash
   git clone <repository-url>
   cd bucket-poc
   \`\`\`

2. **Create and activate Python virtual environment**
   \`\`\`bash
   cd backend
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   \`\`\`

3. **Install Python dependencies**
   \`\`\`bash
   pip install -r requirements.txt
   \`\`\`

4. **Set up PostgreSQL database**
   \`\`\`bash
   # Create database (using psql or pgAdmin)
   createdb bucket_poc_db
   \`\`\`

5. **Configure environment variables**
   Create a `.env` file in the `backend/` directory:
   \`\`\`env
   DEBUG=True
   SECRET_KEY=your-secret-key-here
   DATABASE_URL=postgresql://username:password@localhost:5432/bucket_poc_db
   CORS_ALLOWED_ORIGINS=http://localhost:3000
   \`\`\`

6. **Run database migrations**
   \`\`\`bash
   python manage.py makemigrations
   python manage.py migrate
   \`\`\`

7. **Create superuser (optional)**
   \`\`\`bash
   python manage.py createsuperuser
   \`\`\`

8. **Start Django development server**
   \`\`\`bash
   python manage.py runserver
   \`\`\`
   Backend will be available at `http://localhost:8000`

### Frontend Setup (Next.js)

1. **Navigate to frontend directory**
   \`\`\`bash
   cd frontend
   \`\`\`

2. **Install Node.js dependencies**
   \`\`\`bash
   npm install
   # or
   yarn install
   \`\`\`

3. **Configure environment variables**
   Create a `.env.local` file in the `frontend/` directory:
   \`\`\`env
   NEXT_PUBLIC_API_URL=http://localhost:8000/api
   \`\`\`

4. **Start Next.js development server**
   \`\`\`bash
   npm run dev
   # or
   yarn dev
   \`\`\`
   Frontend will be available at `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register/` - User registration
- `POST /api/auth/login/` - User login
- `POST /api/auth/refresh/` - Refresh JWT token
- `POST /api/auth/password-reset/` - Password reset

### Buckets
- `GET /api/buckets/` - List user's buckets
- `POST /api/buckets/` - Create new bucket
- `GET /api/buckets/{id}/` - Get bucket details
- `PUT /api/buckets/{id}/` - Update bucket
- `DELETE /api/buckets/{id}/` - Delete bucket

### Submissions
- `POST /api/submissions/` - Submit data to bucket
- `GET /api/submissions/` - List submissions
- `POST /api/retrieve/` - Retrieve data from buckets

## Development Workflow

1. **Start both servers**
   - Backend: `cd backend && python manage.py runserver`
   - Frontend: `cd frontend && npm run dev`

2. **Database changes**
   \`\`\`bash
   cd backend
   python manage.py makemigrations
   python manage.py migrate
   \`\`\`

3. **Adding new dependencies**
   - Backend: Add to `requirements.txt` and run `pip install -r requirements.txt`
   - Frontend: Use `npm install <package>` or `yarn add <package>`

## Production Deployment

### Backend (Django)
- Set `DEBUG=False` in production
- Use environment variables for sensitive data
- Configure proper CORS settings
- Use a production WSGI server (Gunicorn)
- Set up proper database connection pooling

### Frontend (Next.js)
- Build the application: `npm run build`
- Deploy to Vercel, Netlify, or similar platform
- Configure production API URL

## Security Considerations

- JWT tokens for stateless authentication
- Password hashing using Django's built-in system
- CORS configuration for cross-origin requests
- Input validation and sanitization
- HTTPS in production
- Environment variable protection

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.
# bucket-manager
