# AgroVision - AI-Powered Crop Disease Diagnosis 🌾

A full-stack web application for diagnosing crop diseases using AI, with gamification features to engage farmers.

## 🚀 Quick Start with Dev Container

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [VS Code](https://code.visualstudio.com/)
- [Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd sihproject
   ```

2. **Configure environment variables**
   ```bash
   # Backend configuration (REQUIRED for backend to work)
   cp backend/.env.sample backend/.env
   # Edit backend/.env and add your API keys

   # Frontend configuration (optional - frontend works without this)
   cp frontend/.env.sample frontend/.env
   ```

3. **Open in Dev Container**
   - Open the project in VS Code
   - Press `F1` or `Cmd+Shift+P` (Mac) / `Ctrl+Shift+P` (Windows)
   - Select: "Dev Containers: Reopen in Container"
   - Wait for the container to build and setup (first time takes 3-5 minutes)
   - Everything installs automatically!

4. **Start the services**

   **Option A - Using convenience scripts (Recommended):**
   ```bash
   # Terminal 1 - Frontend (React/Vite)
   ./start-frontend.sh

   # Terminal 2 - Backend (FastAPI) - only if you need backend
   ./start-backend.sh
   ```

   **Option B - Manual commands:**
   ```bash
   # Terminal 1 - Frontend
   cd frontend
   npm run dev -- --host

   # Terminal 2 - Backend
   cd backend
   source .venv/bin/activate
   uvicorn main:app --reload --host 0.0.0.0
   ```

5. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:8000
   - API Documentation: http://localhost:8000/docs
   - Mobile: http://\<your-ip\>:5173 (when using --host flag)

## 📱 Mobile Access

To test on mobile devices on the same network:
```bash
cd frontend
npm run dev -- --host
```
Then access via `http://<your-ip>:5173` on your mobile device.

## 🛠️ Tech Stack

### Frontend
- **React 19** with Vite
- **Tailwind CSS v4** for styling
- **Framer Motion** for animations
- **Lucide React** for icons
- **Axios** for API calls

### Backend
- **FastAPI** for REST API
- **PostgreSQL** for database
- **Google Cloud Storage** for image storage
- **OpenAI GPT-4** for AI diagnosis (Agent 1)
- **Google Gemini 2.0 Pro** for AI diagnosis (Agent 2)
- **SQLAlchemy** for ORM

## 🎮 Features

- **Multi-step form** with progress tracking
- **Gamification system** with points, levels, badges, and streaks
- **Dual AI agents** for accurate disease diagnosis
- **Weather integration** for contextual analysis
- **Real-time chat** for follow-up questions
- **Multi-language support** (7 Indian languages)
- **Mobile-optimized** responsive design

## 📋 Required API Keys

1. **OpenAI API Key**: https://platform.openai.com/api-keys
2. **Google Gemini API Key**: https://makersuite.google.com/app/apikey
3. **Google Cloud Storage**: https://console.cloud.google.com/storage
4. **Google Maps API Key**: https://console.cloud.google.com/apis/credentials

## 🗄️ Database Setup

The PostgreSQL database is automatically created in the dev container. To initialize tables:

```bash
cd backend
python -c "from app.database import init_db; init_db()"
```

## 🤝 Team Collaboration

### For Team Members Working on Frontend Only:

1. Install Docker Desktop and VS Code with Dev Containers extension
2. Clone the repository
3. Open in Dev Container (VS Code will handle everything)
4. Run `./start-frontend.sh` 
5. Start coding! UI will be running at http://localhost:5173

**Note:** You can work on the frontend without backend or API keys! The UI is fully functional independently.

### For Team Members Working on Full Stack:

1. Install Docker Desktop and VS Code with Dev Containers extension
2. Clone the repository
3. Copy `.env.sample` to `.env` and add API keys
4. Open in Dev Container
5. Run both `./start-frontend.sh` and `./start-backend.sh`
6. Full environment ready!

## 📝 Scripts

### Backend
```bash
# Run server
uvicorn main:app --reload --host 0.0.0.0

# Run with different port
uvicorn main:app --reload --host 0.0.0.0 --port 8001

# Install new dependency
uv add <package-name>
```

### Frontend
```bash
# Development server
npm run dev

# Development server with network access
npm run dev -- --host

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## 🐛 Troubleshooting

**Port already in use:**
```bash
# Find and kill process on port 8000
lsof -ti:8000 | xargs kill -9

# Find and kill process on port 5173
lsof -ti:5173 | xargs kill -9
```

**PostgreSQL connection error:**
- Check if the database container is running: `docker ps`
- Verify DB_PASSWORD in `.env` matches docker-compose.yml

**API keys not working:**
- Ensure `.env` file is in the correct location
- Check for extra spaces or quotes in the API keys
- Restart the backend server after updating `.env`

## 📦 Project Structure

```
sihproject/
├── .devcontainer/          # Dev container configuration
│   ├── devcontainer.json
│   ├── docker-compose.yml
│   └── setup.sh
├── backend/                # FastAPI backend
│   ├── app/               # Application modules
│   ├── main.py            # Main application
│   ├── .env.sample        # Environment template
│   └── pyproject.toml     # Python dependencies
├── frontend/              # React frontend
│   ├── src/
│   │   ├── App.jsx       # Main component
│   │   └── index.css     # Styles
│   ├── .env.sample       # Environment template
│   └── package.json      # Node dependencies
└── README.md
```

## 🎯 Development Workflow

1. Create a new branch for your feature
2. Make changes and test locally
3. Commit with descriptive messages
4. Push and create a pull request
5. Request review from team members

## 📄 License

[Add your license here]

## 👥 Contributors

[Add your team members here]

---

**Need help?** Open an issue or contact the team lead.
