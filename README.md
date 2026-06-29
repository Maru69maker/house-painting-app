# House Painting App

A cross-platform application for visualizing house painting projects. Users can upload photos of their homes and experiment with different paint colors in real-time.

## Features

- 📸 Photo Upload & Preview
- 🎨 Real-time Color Selection
- 🏠 House Structure Visualization
- 💾 Project Saving & History
- 🌐 Web & Mobile Support
- 🚀 AI-powered Wall Detection (optional)

## Project Structure

```
house-painting-app/
├── web/                 # React web application
├── mobile/              # React Native mobile app
├── backend/             # Node.js/Express backend
├── shared/              # Shared utilities & types
└── docs/                # Documentation
```

## Quick Start

### Prerequisites
- Node.js (v16+)
- npm or yarn
- Git

### Web App
```bash
cd web
npm install
npm start
```

### Mobile App
```bash
cd mobile
npm install
npm start
```

### Backend
```bash
cd backend
npm install
npm run dev
```

## Tech Stack

- **Frontend (Web)**: React, TypeScript, Tailwind CSS, Canvas API
- **Mobile**: React Native, Expo
- **Backend**: Node.js, Express, Multer, Sharp for image processing
- **Database**: MongoDB (optional)
- **Image Processing**: OpenCV.js, Sharp

## API Endpoints

- `POST /api/upload` - Upload house photo
- `POST /api/process` - Process image with color overlay
- `GET /api/projects` - Get user projects
- `POST /api/projects` - Save project
- `GET /api/colors` - Get color palettes

## License

MIT