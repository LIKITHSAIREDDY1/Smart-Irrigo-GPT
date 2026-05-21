# Smart Irrigo GPT - Complete Setup & Documentation

## Overview

**Smart Irrigo GPT** is a production-ready, AI-powered smart farming platform that revolutionizes irrigation management and crop monitoring. Combining real-time IoT sensor data, weather forecasting, and advanced AI recommendations, Smart Irrigo GPT helps farmers optimize water usage, reduce waste, and maximize crop productivity.

## Key Features

### 1. Smart Irrigation System
- 📊 Real-time soil moisture monitoring
- 🤖 AI-based irrigation recommendations
- 💧 Water usage optimization and tracking
- ⚠️ Threshold-based alerts for dry/wet soil
- 📅 Automatic irrigation scheduling

### 2. Crop Management
- 🌾 Complete crop lifecycle tracking
- 📈 Growth stage monitoring
- 🏥 Crop health assessment and alerts
- 🌱 Fertilizer recommendations
- 🦠 Disease and pest risk detection

### 3. Weather Integration
- ⛈️ Real-time weather data integration
- 🌧️ 7-day weather forecasting
- 🌡️ Temperature, humidity, and rainfall tracking
- 🎯 Weather-based irrigation optimization

### 4. AI Assistant (Smart Irrigo GPT)
- 💬 Natural language farming chatbot
- 🎓 Expert farming guidance
- 🚀 Context-aware recommendations
- 📚 Knowledge base of farming best practices

### 5. Real-Time Dashboard
- 📡 Live sensor data visualization
- 📊 Interactive charts and analytics
- 🏠 Farm health score
- ⚡ Real-time notifications
- 📱 Responsive mobile interface

### 6. Alerts & Notifications
- 📧 Email notifications
- 📱 In-app alerts
- 🔔 SMS alerts (optional)
- ⚙️ Customizable thresholds

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript, Tailwind CSS
- **Backend**: Node.js, Next.js API Routes
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: NextAuth.js with JWT
- **AI**: OpenAI API integration
- **Real-Time**: WebSockets, MQTT
- **Charts**: Recharts
- **Deployment**: Vercel, Railway/Render/Neon

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- npm or yarn
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/smart-irrigo-gpt.git
cd smart-irrigo-gpt
```

2. **Install dependencies**
```bash
npm install
```

3. **Setup environment variables**
```bash
cp .env.example .env.local
```

Edit `.env.local` and add your credentials:
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/smart_irrigo_gpt"

# Authentication
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-generate-with-openssl-rand-base64-32"

# AI & APIs
OPENAI_API_KEY="sk-..."
OPENWEATHER_API_KEY="..."

# Email Service
SMTP_HOST="smtp.gmail.com"
SMTP_USER="your-email@gmail.com"
SMTP_PASSWORD="app-password"

# Optional: SMS Service
TWILIO_ACCOUNT_SID="..."
TWILIO_AUTH_TOKEN="..."
```

4. **Setup database**
```bash
npm run prisma:generate
npm run prisma:migrate
```

5. **Start development server**
```bash
npm run dev
```

Visit `http://localhost:3000`

### Demo Credentials
- **Email**: demo@farm.com
- **Password**: password123

## Project Structure

```
smart-irrigo-gpt/
├── app/
│   ├── api/                    # Backend API routes
│   │   ├── auth/              # Authentication endpoints
│   │   ├── farms/             # Farm management
│   │   ├── crops/             # Crop management
│   │   ├── sensors/           # Sensor data endpoints
│   │   ├── weather/           # Weather integration
│   │   ├── ai/                # AI endpoints
│   │   └── notifications/     # Notification management
│   ├── dashboard/             # Main dashboard
│   ├── crops/                 # Crop pages
│   ├── sensors/               # Sensor pages
│   ├── irrigation/            # Irrigation management
│   ├── ai-chat/               # AI chat interface
│   ├── analytics/             # Analytics dashboards
│   ├── settings/              # Settings pages
│   └── auth/                  # Authentication pages
├── components/
│   ├── ui/                    # Reusable UI components
│   ├── charts/                # Chart components
│   ├── Sidebar.tsx            # Navigation sidebar
│   ├── Header.tsx             # Top header
│   └── ...
├── lib/
│   ├── services/              # API service functions
│   ├── utils/                 # Helper functions
│   ├── types/                 # TypeScript types
│   ├── hooks/                 # React hooks
│   └── config/                # Configuration
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── migrations/            # Migration files
├── public/                    # Static assets
├── docs/                      # Documentation
└── package.json
```

## Core Features Setup

### 1. Authentication Setup

The app includes JWT-based authentication with NextAuth.js:

```typescript
// Login
const { data } = await authService.login(email, password);
localStorage.setItem('authToken', data.token);

// Get current user
const { data: user } = await authService.getCurrentUser();

// Logout
await authService.logout();
```

### 2. Farm Management

Create and manage multiple farms:

```typescript
// Get farms
const { data: farms } = await farmService.getFarms();

// Create farm
const { data: farm } = await farmService.createFarm({
  name: 'Green Valley',
  location: 'Punjab',
  area: 50,
  farmType: 'rice',
});

// Get farm health
const { data: health } = await farmService.getFarmHealth(farmId);
```

### 3. Crop Tracking

Monitor crops from sowing to harvesting:

```typescript
// Create crop
const { data: crop } = await cropService.createCrop({
  farmId,
  name: 'Rice',
  variety: 'Basmati',
  sowingDate: new Date('2024-05-01'),
  area: 20,
  growthStage: 'GERMINATION',
});

// Update growth stage
await cropService.updateGrowthStage(cropId, 'VEGETATIVE');

// Get crop analytics
const { data: analytics } = await cropService.getCropAnalytics(cropId);
```

### 4. IoT Sensor Integration

Connect hardware sensors (ESP32, Arduino):

```typescript
// Add sensor
const { data: sensor } = await sensorService.createSensor({
  farmId,
  sensorId: 'DHT22-001',  // Hardware ID
  name: 'Field A Moisture',
  type: 'SOIL_MOISTURE',
  location: 'Field A',
});

// Log sensor data
await sensorService.addSensorData(sensorId, 65, '%');

// Get sensor readings
const { data: readings } = await sensorService.getLatestReadings(farmId);
```

### 5. Weather Integration

```typescript
// Get current weather
const { data: weather } = await weatherService.getWeather(farmId);

// Get 7-day forecast
const { data: forecast } = await weatherService.getForecast(farmId, 7);

// Get optimal irrigation time
const { data: optimalTime } = await weatherService.getOptimalIrrigationTime(farmId);
```

### 6. AI Recommendations

```typescript
// Get farm recommendations
const { data: recs } = await aiService.getFarmRecommendations(farmId);

// Get specific recommendations
const { data: cropRecs } = await aiService.getCropRecommendations(cropId);
const { data: irrigRecs } = await aiService.getIrrigationRecommendations(cropId);
const { data: fertRecs } = await aiService.getFertilizerRecommendations(cropId);

// AI Chat
const { data: chat } = await aiService.sendMessage('When should I water?');
```

### 7. Irrigation Scheduling

```typescript
// Create irrigation schedule
const { data: schedule } = await farmService.createIrrigationSchedule({
  farmId,
  cropId,
  scheduledDate: new Date(Date.now() + 2 * 24 * 60 * 60 * 1000),
  duration: 60,  // minutes
  waterQuantity: 5000,  // liters
  aiRecommended: true,
});
```

## Database Schema

### Key Models

**User**
- Authentication and profile management
- Role-based access (Admin, Farmer, Technician)

**Farm**
- Multi-farm support
- Location tracking (latitude/longitude)
- Farm characteristics (soil type, water source)

**Crop**
- Lifecycle tracking
- Growth stages
- Health status monitoring

**Sensor**
- Hardware integration
- Real-time data collection
- Battery and status monitoring

**IrrigationSchedule**
- Automated scheduling
- AI recommendations
- Execution tracking

**WeatherData**
- Real-time weather
- Forecast data
- Integration with external APIs

**AIChat**
- Chat history
- Context preservation
- Recommendation tracking

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update profile

### Farms
- `GET /api/farms` - List farms
- `POST /api/farms` - Create farm
- `GET /api/farms/[id]` - Get farm details
- `PUT /api/farms/[id]` - Update farm
- `GET /api/farms/[id]/stats` - Get dashboard stats
- `GET /api/farms/[id]/health` - Get farm health

### Crops
- `GET /api/crops` - List crops
- `POST /api/crops` - Create crop
- `GET /api/crops/[id]` - Get crop details
- `GET /api/crops/[id]/analytics` - Get crop analytics

### Sensors
- `GET /api/sensors` - List sensors
- `POST /api/sensors` - Create sensor
- `GET /api/sensors/[id]/data` - Get sensor data
- `POST /api/sensors/[id]/data` - Add sensor reading

### Weather
- `GET /api/weather` - Get current weather
- `GET /api/weather/forecast` - Get forecast
- `GET /api/weather/alerts` - Get weather alerts

### AI
- `POST /api/ai/chat` - Send message to AI
- `GET /api/ai/recommendations/farm` - Get farm recommendations
- `GET /api/ai/recommendations/crop` - Get crop recommendations

## Frontend Components

### Dashboard
- Dashboard home with statistics
- Real-time data visualization
- Quick action buttons

### Farm Management
- Farm creation and editing
- Multi-farm support
- Farm health overview

### Crop Management
- Add/edit crops
- Track growth stages
- Monitor health status

### Sensor Monitoring
- Real-time sensor readings
- Data visualization
- Sensor management

### AI Chat
- Natural language interface
- Recommendation display
- Chat history

### Analytics
- Water usage trends
- Crop health distribution
- Monthly reports

## Deployment

### Deploy to Vercel

1. Push code to GitHub
2. Connect repository to Vercel
3. Add environment variables
4. Deploy

```bash
npm run build
npm start
```

### Database Deployment

**Option 1: Neon (PostgreSQL)**
```bash
# Get connection string and add to .env
DATABASE_URL="postgresql://..."
```

**Option 2: Railway**
- Connect PostgreSQL service
- Add DATABASE_URL to environment

**Option 3: Supabase**
- Create Supabase project
- Use provided connection string

### Environment Variables (Production)

```env
DATABASE_URL="postgresql://..."
NEXTAUTH_URL="https://yourdomain.com"
NEXTAUTH_SECRET="...generate secure random..."
OPENAI_API_KEY="sk-..."
OPENWEATHER_API_KEY="..."
NEXT_PUBLIC_API_URL="https://yourdomain.com"
```

## Common Issues & Solutions

### Issue: Database connection failed
**Solution**: Check DATABASE_URL format and PostgreSQL service is running

### Issue: MQTT connection refused
**Solution**: Verify MQTT broker URL and network connectivity

### Issue: OpenAI API errors
**Solution**: Check API key is valid and has sufficient credits

### Issue: Sensor data not updating
**Solution**: Verify sensor connection and data format matches schema

## Performance Optimization

1. **Enable database indexing** on frequently queried fields
2. **Implement caching** for weather data (30 minutes)
3. **Use pagination** for large datasets
4. **Optimize images** in public folder
5. **Enable compression** on API responses
6. **Use CDN** for static assets

## Security Best Practices

1. ✅ JWT authentication with secure tokens
2. ✅ Environment variable protection
3. ✅ Input validation with Zod
4. ✅ SQL injection prevention (Prisma)
5. ✅ Rate limiting on API routes
6. ✅ HTTPS enforcement in production
7. ✅ CORS configuration

## Future Enhancements

- [ ] Mobile native app (React Native)
- [ ] Advanced ML predictions
- [ ] Soil health analysis
- [ ] Multi-language support
- [ ] Voice commands
- [ ] Drone integration
- [ ] Marketplace for equipment
- [ ] Community features

## Contributing

1. Fork the repository
2. Create feature branch
3. Make changes with tests
4. Submit pull request

## License

MIT License - See LICENSE file

## Support

- 📧 Email: support@smartirrigogpt.com
- 💬 Discord: [Join Community]
- 📖 Docs: https://docs.smartirrigogpt.com
- 🐛 Issues: https://github.com/yourrepo/issues

---

**Built with ❤️ for farmers worldwide**
