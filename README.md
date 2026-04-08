# 🐄 Cattle Monitoring System Backend

Backend API server for a prototype cattle monitoring system.

## 🛠 Tech Stack

- **Node.js** + **Express.js** - server framework
- **MongoDB** + **Mongoose** - database
- **Multer** - file upload handling
- **Axios** - external API communication
- **JWT** - authentication token
- **OpenWeatherMap API** - weather data
- **Roboflow API** - AI video analysis (mocked)

## 📁 Project Structure

```
Backend/
├── controllers/          # Business logic
│   ├── uploadController.js
│   └── analysisController.js
├── middleware/           # Middleware
│   ├── auth.js
│   └── errorHandler.js
├── models/               # MongoDB schemas
│   ├── Video.js
│   └── Alert.js
├── routes/               # API routes
│   ├── auth.js
│   ├── upload.js
│   ├── weather.js
│   ├── analysis.js
│   └── soundCheck.js
├── services/             # External service integrations
│   ├── roboflowService.js
│   └── weatherService.js
├── utils/                # Utilities
│   └── logger.js
├── uploads/              # Uploaded file storage
├── logs/                 # Log files
├── server.js             # Main server file
├── package.json
└── README.md
```

## 🚀 Installation and Run

### 1. Install dependencies

```bash
cd Backend
npm install
```

### 2. Configure environment variables

Create a `.env` file and set the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/cattle-monitoring

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Admin Password (for simple auth)
ADMIN_PASSWORD=admin123

# External APIs
ROBOFLOW_API_KEY=your-roboflow-api-key
ROBOFLOW_API_URL=https://api.roboflow.com/detect
OPENWEATHER_API_KEY=your-openweather-api-key
OPENWEATHER_API_URL=https://api.openweathermap.org/data/2.5

# File Upload Configuration
MAX_FILE_SIZE=100MB
UPLOAD_PATH=./uploads
```

### 3. Start MongoDB

Make sure MongoDB is running locally:

```bash
# Start MongoDB (macOS)
brew services start mongodb-community

# Or use Docker
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

### 4. Run the server

```bash
# Development mode
npm run dev

# Production mode
npm start
```

The server runs at `http://localhost:5000`.

## 📡 API Endpoints

### 🔐 Authentication

- `POST /api/auth` - password authentication

### 📹 Video Upload

- `POST /api/upload` - upload video and run analysis
- `GET /api/upload` - get uploaded video list
- `DELETE /api/upload/:videoId` - delete a video

### 🌤️ Weather

- `GET /api/weather?lat=xx&lon=yy` - current weather information
- `GET /api/weather/forecast?lat=xx&lon=yy` - weather forecast
- `GET /api/weather/alerts?lat=xx&lon=yy` - weather alerts

### 📊 Analysis Results

- `GET /api/analysis/:videoId` - analysis result for a specific video
- `GET /api/analysis/summary` - summary of analysis results
- `GET /api/analysis/patterns` - abnormal behavior patterns
- `GET /api/analysis/tracking` - cattle count tracking

### 🔊 Sound Check (Future Feature)

- `POST /api/sound-check` - audio analysis
- `GET /api/sound-check/status` - feature status

### 🏥 Health Check

- `GET /api/health` - server status

## 🔧 Key Features

### 1. Video Upload and AI Analysis

- Supports multiple video formats (MP4, AVI, MOV, WMV, FLV, WebM, MKV)
- File size limit (default: 100MB)
- Cattle detection and abnormal behavior analysis via Roboflow AI model
- Fast responses through asynchronous processing

### 2. Weather Integration

- OpenWeatherMap API integration
- Real-time weather data and alerts
- Weather condition analysis for cattle farming impact
- Location-based weather data

### 3. Alert System

- Automatic alerts on abnormal behavior detection
- Weather warning alerts
- No-cattle-detected alerts
- Real-time alert generation

### 4. Data Analysis

- Cattle count tracking
- Abnormal behavior pattern analysis
- Weather-based analysis statistics
- Time-based pattern analysis

### 5. Security

- Simple password-based authentication
- JWT token management
- Secure file upload handling
- Rate limiting

## 🧪 Development Mode

The following features are enabled in development mode:

- **Mock data**: test without real API keys
- **Detailed logging**: all requests and responses are written to log files
- **Error stack traces**: detailed error information in development
- **Hot reload**: automatic server restart via nodemon

## 📝 Logging System

All API requests and system events are logged daily in the `logs/` directory:

- `YYYY-MM-DD.log` - daily log file
- Log levels: INFO, WARN, ERROR, DEBUG
- Structured log format

## 🔮 Roadmap

### Phase 2 (Q2 2024)

- [ ] Implement sound analysis feature
- [ ] Add real-time streaming support
- [ ] Build mobile app API
- [ ] Enhance alert system

### Phase 3 (Q3 2024)

- [ ] Improve machine learning model
- [ ] Add predictive analytics
- [ ] Build dashboard API
- [ ] Add user management system

## 🐛 Troubleshooting

### MongoDB connection failure

```bash
# Check MongoDB status
brew services list | grep mongodb

# Restart MongoDB
brew services restart mongodb-community
```

### Port conflict

```bash
# Check port usage
lsof -i :5000

# Use a different port
PORT=5001 npm run dev
```

### File upload failure

- Check file size limit
- Verify supported file formats
- Check upload directory permissions

## 📞 Support

If you run into issues, check the following:

1. Log files (`logs/` directory)
2. Environment variable configuration
3. MongoDB connection status
4. API key validity

## 📄 License

MIT License
