# Video Sentiment Analysis Platform

A full-stack application for uploading, processing, and analyzing video content. This project features a Python FastAPI backend and a React frontend, utilizing MongoDB for data storage and Socket.IO for real-time updates.

## Features

- **User Authentication**: Secure registration and login using JWT (JSON Web Tokens).
- **Video Upload**: Support for uploading video files (MP4, MPEG, QuickTime, AVI).
- **Real-time Processing**: Mock video processing with real-time progress updates via Socket.IO.
- **Sensitivity Analysis**: Automated content sensitivity detection (Safe/Flagged).
- **Video Streaming**: Adaptive video streaming with range request support.
- **Dashboard**: User dashboard to manage uploaded videos and view analysis results.
- **Responsive Design**: Modern UI built with React, Tailwind CSS, and Radix UI.

## Tech Stack

### Backend
- **Framework**: FastAPI (Python)
- **Database**: MongoDB (Motor async driver)
- **Real-time**: Python-SocketIO
- **Authentication**: PyJWT, Passlib (Bcrypt)
- **Server**: Uvicorn (ASGI)

### Frontend
- **Framework**: React.js
- **Styling**: Tailwind CSS, Radix UI Primitives
- **State/Networking**: Axios, Socket.IO Client
- **Routing**: React Router

## Prerequisites

- **Python** 3.8+
- **Node.js** 16+
- **MongoDB** (Local or Atlas URI)

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/NishanthGB/full-stack.git
cd full-stack
```

### 2. Backend Setup
Navigate to the backend directory and set up the Python environment.

```bash
cd backend

# Create virtual environment (optional but recommended)
python -m venv venv
# Windows
.\venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

**Configuration**:
The backend uses a `.env` file. Ensure it exists (or create one) with the following:
```env
MONGO_URL="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority"
DB_NAME="video_sentiment"
JWT_SECRET_KEY="your-secret-key-change-in-production"
FRONTEND_URL="http://localhost:3000"
CORS_ORIGINS="http://localhost:3000"
```

**Run the Server**:
```bash
# Run with uvicorn directly
python -m uvicorn server:app --reload --port 5000
```
The backend will start at `http://localhost:5000`.

### 3. Frontend Setup
Navigate to the frontend directory and install dependencies.

```bash
cd ../frontend

# Install dependencies
# Note: Use --legacy-peer-deps if you encounter dependency conflicts
npm install --legacy-peer-deps
```

**Configuration**:
Ensure the `.env` file exists in `frontend/` with:
```env
REACT_APP_API_URL="http://localhost:5000"
```

**Run the Application**:
```bash
npm start
```
The frontend will start at `http://localhost:3000`.

## Usage

1.  Open `http://localhost:3000` in your browser.
2.  Register a new account or login.
3.  Upload a video file from the dashboard.
4.  Watch the real-time processing progress.
5.  View the analysis result (Safe/Flagged) and play the video.

## API Documentation

Once the backend is running, you can access the interactive API docs at:
- **Swagger UI**: `http://localhost:5000/docs`
- **ReDoc**: `http://localhost:5000/redoc`

## License

This project is open source.