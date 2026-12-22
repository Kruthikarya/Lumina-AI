# Lumina AI an AI-driven youth employability and skill development platform for career readiness and opportunity alignment

**Intelligent AI-Based System for Youth Employability Enhancement and Skill Development for Sustainable Socio-Economic Growth**

An AI-powered career guidance platform for students featuring resume analysis, aptitude assessments, mock interviews, job matching, and personalized career roadmaps.

## 🌟 Overview

Lumina AI is a comprehensive career development platform designed to help students navigate their professional journey. From resume optimization to interview preparation and job discovery, Lumina AI leverages artificial intelligence to provide personalized guidance at every step.

## ✨ Features

### 🎯 For Students
- **AI Resume Analysis** - Upload PDF/DOCX resumes for instant AI-powered feedback, ATS scoring, and improvement suggestions
- **Aptitude Assessments** - Practice quantitative, logical, verbal, and technical aptitude tests with detailed explanations
- **Mock Interviews** - AI-driven mock interviews with real-time feedback on communication, technical knowledge, and behavioral responses
- **Personalized Career Roadmaps** - Dynamic learning paths based on skills, interests, and target roles
- **Job & Internship Discovery** - Curated opportunities with smart matching based on profile and preferences
- **Progress Tracking** - Comprehensive analytics dashboard with skill gap analysis and learning progress
- **Skill Gap Analysis** - Identify missing skills for target roles with recommended learning resources

### 🏢 For Recruiters
- **Candidate Management** - View, filter, and shortlist candidates with AI-powered ranking
- **Placement Drive Management** - Create and manage campus recruitment drives
- **Analytics Dashboard** - Hiring metrics, candidate pipeline, and conversion tracking
- **Automated Shortlisting** - AI-based candidate screening and ranking

### 👨‍💼 For Administrators
- **User Management** - Role-based access control (Student, Recruiter, Admin)
- **Platform Analytics** - System-wide metrics, engagement tracking, and usage reports
- **Content Management** - Manage aptitude questions, interview templates, and learning resources

##🛠 Tech Stack Used

### Backend
| Category | Technologies |
|----------|--------------|
| **Runtime** | Node.js 22+ (ES Modules) |
| **Framework** | Express.js 4.21+ |
| **Language** | TypeScript 5.8+ |
| **Database** | SQLite (better-sqlite3) with file-based persistence |
| **Authentication** | JWT (jsonwebtoken) + bcryptjs for password hashing |
| **Validation** | Zod 3.24+ + express-validator |
| **File Processing** | Multer, mammoth (DOCX), pdf-parse (PDF) |
| **AI/ML** | Google Gemini API integration |
| **Security** | Helmet, CORS, express-rate-limit, cookie-parser |
| **Testing** | Vitest 2.1+ with Supertest |
| **Development** | tsx watch mode, TypeScript compilation |

### Frontend
| Category | Technologies |
|----------|--------------|
| **Framework** | React 19.2+ with TypeScript |
| **Build Tool** | Vite 8.0+ with TanStack Start (SSR) |
| **Routing** | TanStack Router 1.168+ (file-based, type-safe) |
| **State Management** | TanStack Query 5.83+ (server state) + React Context (client state) |
| **Styling** | Tailwind CSS 4.2+ with CSS-first configuration |
| **UI Components** | Radix UI primitives + custom components |
| **Forms** | React Hook Form 7.71+ + Zod resolvers |
| **Charts** | Recharts 2.15+ |
| **Animations** | Framer Motion 12.40+ |
| **Code Editor** | react-simple-code-editor + PrismJS |
| **Notifications** | Sonner 2.0+ |
| **Icons** | Lucide React 0.575+ |
| **Fonts** | Manrope & Sora (via @fontsource) |

### DevOps & Infrastructure
| Category | Technologies |
|----------|--------------|
| **Containerization** | Docker + Docker Compose (multi-stage builds) |
| **Frontend Runtime** | Nitro (node-server preset) on Node.js 22 Alpine |
| **Backend Runtime** | Node.js 22 Alpine with compiled TypeScript |
| **Development** | Hot reload via Vite dev server + tsx watch |
| **Linting** | ESLint 9 + Prettier + TypeScript ESLint |
| **Type Checking** | TypeScript 5.8 strict mode |

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Lumina AI Platform                        │
├─────────────────────────────────────────────────────────────────┤
│  Frontend (React 19 + TanStack Start)        Backend (Express)  │
│  ┌─────────────────────────────────┐        ┌────────────────┐  │
│  │ Pages / Routes                  │        │ Modules        │  │
│  │ ├── Student Dashboard           │◄──────►│ ├── Auth       │  │
│  │ ├── Resume Builder/Analyzer     │        │ ├── Students   │  │
│  │ ├── Aptitude Assessments        │        │ ├── Resumes    │  │
│  │ ├── Mock Interviews             │        │ ├── Jobs       │  │
│  │ ├── Career Roadmaps             │        │ ├── Career     │  │
│  │ ├── Job/Internship Board        │        │ ├── Sessions   │  │
│  │ ├── Recruiter Portal            │        │ ├── Recruiters │  │
│  │ └── Admin Panel                 │        │ ├── AI         │  │
│  └─────────────────────────────────┘        └────────────────┘  │
│           │                                            │         │
│           ▼                                            ▼         │
│  ┌─────────────────────────────────┐        ┌────────────────┐  │
│  │ Shared                          │        │ Services       │  │
│  │ ├── Types (Zod schemas)         │        │ ├── Database   │  │
│  │ ├── API Client (TanStack Query) │        │ ├── Auth       │  │
│  │ └── UI Components (Radix UI)    │        │ ├── File Upload│  │
│  └─────────────────────────────────┘        │ ├── AI/Gemini  │  │
│                                             └────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
Lumina/
├── backend/                          # Express.js API Server
│   ├── src/
│   │   ├── app.ts                    # Express app configuration
│   │   ├── server.ts                 # Entry point
│   │   ├── config.ts                 # Environment configuration
│   │   ├── middleware/               # Auth, error handling, validation
│   │   ├── modules/                  # Feature modules
│   │   │   ├── auth/                 # Authentication & authorization
│   │   │   ├── students/             # Student profiles & progress
│   │   │   ├── resumes/              # Resume upload, parsing, AI analysis
│   │   │   ├── jobs/                 # Job/internship listings
│   │   │   ├── career/               # Roadmaps, skill gap analysis
│   │   │   ├── sessions/             # Aptitude & interview sessions
│   │   │   ├── recruiters/           # Recruiter dashboard & drives
│   │   │   ├── notifications/        # Real-time notifications
│   │   │   ├── skills/               # Skill taxonomy & assessment
│   │   │   └── ai/                   # Google Gemini integration
│   │   ├── services/                 # Shared services (DB, auth, files)
│   │   └── utils/                    # Helpers, constants, types
│   ├── tests/                        # Vitest unit & integration tests
│   ├── Dockerfile                    # Multi-stage Docker build
│   └── package.json
│
├── lumina-spark-39/                  # React Frontend (TanStack Start)
│   ├── src/
│   │   ├── routes/                   # File-based routing
│   │   │   ├── student/              # Student-facing pages
│   │   │   ├── recruiter/            # Recruiter portal
│   │   │   ├── admin/                # Admin panel
│   │   │   └── api/                  # API routes (SSR endpoints)
│   │   ├── components/               # Reusable UI components
│   │   ├── hooks/                    # Custom React hooks
│   │   ├── services/                 # API clients & business logic
│   │   ├── lib/                      # Utilities, validators, helpers
│   │   └── styles.css                # Global styles + Tailwind
│   ├── public/                       # Static assets
│   ├── docker-compose.yml            # Orchestration config
│   ├── Dockerfile                    # Multi-stage build (deps → build → runner)
│   └── package.json
│
├── uploads/                          # File upload storage (gitignored)
├── .github/                          # GitHub workflows & templates
└── README.md
```

<img width="1906" height="907" alt="Screenshot 2026-10-29 180640" src="https://github.com/user-attachments/assets/9a5b235d-e341-4678-a152-c4f5ba743d06" />
<img width="1917" height="911" alt="Screenshot 2026-10-29 175525" src="https://github.com/user-attachments/assets/dc06287b-e66a-4e02-ba86-ec0eb530db39" /> <img width="1907" height="897" alt="Screenshot 2026-12-22 225030" src="https://github.com/user-attachments/assets/2e2dd31a-4961-4d64-817e-54740edac106" />
<img width="1907" height="871" alt="Screenshot 2026-10-29 175606" src="https://github.com/user-attachments/assets/fd405259-2c26-47f7-9bc8-d40abd82674b" />
<img width="1896" height="876" alt="Screenshot 2026-10-29 175628" src="https://github.com/user-attachments/assets/fcf4be1e-eee3-4508-9f2d-4c33c535e4ef" />
<img width="1917" height="897" alt="Screenshot 2026-10-29 180224" src="https://github.com/user-attachments/assets/9075ef41-1b02-4b29-86e4-395b84db035b" /> <img width="1911" height="902" alt="Screenshot 2026-10-29 180457" src="https://github.com/user-attachments/assets/af9580b9-ea76-4c25-88ec-960e6cf59fe3" /> <img width="1580" height="887" alt="Screenshot 2026-10-29 180531" src="https://github.com/user-attachments/assets/ae9cb291-4ca0-4ce1-821f-a5b28b5ce79d" />
<img width="1901" height="892" alt="Screenshot 2026-10-29 180600" src="https://github.com/user-attachments/assets/a138a3f2-7b84-4489-b730-c06404ddb55a" />
<img width="1916" height="896" alt="Screenshot 2026-10-30 204538" src="https://github.com/user-attachments/assets/934f3517-88f4-4687-b2e9-9d2eaf7c7121" />
<img width="1916" height="896" alt="Screenshot 2026-10-30 204538" src="https://github.com/user-attachments/assets/0ec118ef-ba0f-42eb-867c-ac741d25428d" />
<img width="1905" height="898" alt="Screenshot 2026-10-29 180907" src="https://github.com/user-attachments/assets/7f4b31fe-f301-4530-af1f-5e7ae3c0debc" />
<img width="1892" height="886" alt="Screenshot 2026-10-29 181027" src="https://github.com/user-attachments/assets/93828c39-a4f7-4538-9f02-62dae9c9c35a" />

## 🚀 Getting Started
### Prerequisites
- Node.js 22+
- Docker & Docker Compose (for containerized deployment)
- Google Gemini API key (for AI features)

### Option 1: Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/Kruthikarya/Lumina-AI.git
cd Lumina-AI/lumina-spark-39

# Copy environment files
cp .env.example .env
cp ../backend/.env.example ../backend/.env

# Edit .env files with your API keys
# Required: GEMINI_API_KEY, JWT_SECRET

# Build and start all services
docker compose up --build -d

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:4000
# Health Check: http://localhost:4000/api/health
```

### Option 2: Local Development

#### Backend
```bash
cd backend
cp .env.example .env
# Edit .env with your configuration

npm install
npm run dev          # Development with hot reload (tsx watch)
# or
npm run build && npm start  # Production build
```

#### Frontend
```bash
cd lumina-spark-39
cp .env.example .env
# Edit .env with your configuration

npm install
npm run dev          # Development server on port 5173
# or
npm run build && npm run preview  # Production preview
```

### Environment Variables

#### Backend (`backend/.env`)
```env
# Server
PORT=4000
NODE_ENV=development

# Database
DATABASE_PATH=./data/lumina.db

# Authentication
JWT_SECRET=your-super-secret-jwt-key-min-32-chars
JWT_EXPIRES_IN=7d

# AI (Google Gemini)
GEMINI_API_KEY=your-gemini-api-key

# File Upload
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10485760

# CORS
FRONTEND_URL=http://localhost:3000
```

#### Frontend (`lumina-spark-39/.env`)
```env
# API
VITE_API_BASE_URL=http://localhost:4000

# Optional: Analytics, feature flags
```

## 📡 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/auth/logout` | Logout user |
| GET | `/api/auth/me` | Get current user profile |

### Students
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students/profile` | Get student profile |
| PUT | `/api/students/profile` | Update profile |
| GET | `/api/students/progress` | Get learning progress |
| GET | `/api/students/analytics` | Get dashboard analytics |

### Resumes
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/resumes/upload` | Upload resume (PDF/DOCX) |
| GET | `/api/resumes` | List user resumes |
| GET | `/api/resumes/:id` | Get resume details |
| POST | `/api/resumes/:id/analyze` | Trigger AI analysis |
| GET | `/api/resumes/:id/analysis` | Get analysis results |

### Jobs & Opportunities
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/jobs` | List jobs (with filters) |
| GET | `/api/jobs/:id` | Get job details |
| POST | `/api/jobs/:id/apply` | Apply to job |

### Assessments & Sessions
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/sessions/aptitude/start` | Start aptitude test |
| POST | `/api/sessions/aptitude/submit` | Submit answers |
| GET | `/api/sessions/aptitude/:id/results` | Get results |
| POST | `/api/sessions/interview/start` | Start mock interview |
| POST | `/api/sessions/interview/respond` | Submit interview response |

### Career & Roadmaps
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/career/roadmaps` | List available roadmaps |
| GET | `/api/career/roadmaps/:id` | Get roadmap details |
| POST | `/api/career/skill-gap` | Analyze skill gaps |

### Recruiter (Requires Recruiter Role)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/recruiter/candidates` | List candidates |
| GET | `/api/recruiter/candidates/:id` | Get candidate details |
| POST | `/api/recruiter/drives` | Create placement drive |
| GET | `/api/recruiter/analytics` | Get hiring analytics |

## 🧪 Testing

```bash
# Backend tests
cd backend
npm run test           # Run all tests
npm run test -- --watch  # Watch mode

# Frontend linting
cd lumina-spark-39
npm run lint           # ESLint + Prettier check
npm run format         # Auto-fix formatting
```

## 🐳 Docker Deployment

The project includes production-ready Docker configurations:

```yaml
# lumina-spark-39/docker-compose.yml
services:
  backend:
    build: ../backend
    ports: ["4000:4000"]
    environment: [...]
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:4000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    volumes:
      - ../backend/data:/app/data
      - ../backend/uploads:/app/uploads

  web:
    build: .
    ports: ["3000:3000"]
    environment: [...]
    depends_on:
      backend:
        condition: service_healthy
```

### Build Images
```bash
cd lumina-spark-39
docker compose build
```

### Run in Production
```bash
docker compose up -d
```

### View Logs
```bash
docker compose logs -f backend
docker compose logs -f web
```

## 🔐 Security Features

- **Authentication**: JWT-based with secure httpOnly cookies
- **Password Hashing**: bcryptjs with cost factor 12
- **Rate Limiting**: Express-rate-limit on auth endpoints
- **Security Headers**: Helmet.js for CSP, HSTS, XSS protection
- **Input Validation**: Zod schemas on all API endpoints
- **File Upload Security**: Type validation, size limits, sanitized filenames
- **CORS**: Configured for specific frontend origin
- **SQL Injection Prevention**: Parameterized queries via better-sqlite3

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow TypeScript strict mode
- Write tests for new backend functionality
- Run `npm run lint` and `npm run format` before committing
- Keep commits atomic and messages descriptive

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [TanStack](https://tanstack.com/) for the amazing React ecosystem (Router, Query, Start)
- [Radix UI](https://www.radix-ui.com/) for accessible component primitives
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling
- [Google Gemini](https://ai.google.dev/) for AI capabilities
- [Lucide](https://lucide.dev/) for beautiful icons

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/Kruthikarya/Lumina-AI/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Kruthikarya/Lumina-AI/discussions)
- **Email**: kruthikarya@example.com

---

<p align="center">
  Built with ❤️ for students everywhere
</p>
