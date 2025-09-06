# FitCore - Ultimate Fitness Companion

A comprehensive full-stack health and fitness tracking application built with the MERN stack (MongoDB, Express.js, React.js, Node.js). Track your workouts, diet, water intake, and earn badges for your fitness achievements.

## Features

### 🏋️ Workout Tracking
- Log different types of workouts (cardio, strength, yoga, running, cycling, swimming)
- Track duration and calories burned
- Upload workout images
- View workout history and analytics

### 🍎 Diet Tracking
- Log meals with calories and meal types (breakfast, lunch, dinner, snack)
- Upload food images
- Daily calorie breakdown with pie charts
- Meal planning for the week

### 💧 Water Intake Tracker
- Track daily water consumption
- Animated water glass icons
- Progress bars with goal tracking
- Weekly water intake analytics

### 🏆 Streaks & Badges
- Track consecutive workout, diet, and water intake days
- Earn badges for achievements
- Motivational messages and progress tracking

### 📊 Dashboard & Analytics
- Comprehensive dashboard with daily stats
- Weekly and monthly analytics
- Charts and visualizations
- Profile management

### 🎨 Dark Theme Design
- Modern black theme with neon accents
- Responsive design for all devices
- Smooth animations and transitions
- Professional card layouts

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Multer** - File uploads
- **bcryptjs** - Password hashing

### Frontend
- **React.js** - Frontend framework
- **React Router** - Client-side routing
- **Tailwind CSS** - Styling
- **Chart.js** - Data visualization
- **Axios** - HTTP client
- **React Hot Toast** - Notifications
- **Lucide React** - Icons

## Project Structure

```
fitcore/
├── backend/
│   ├── models/          # MongoDB models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   ├── uploads/         # Uploaded images
│   ├── server.js        # Express server
│   └── package.json
├── frontend/
│   ├── public/          # Static files
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Page components
│   │   ├── contexts/    # React contexts
│   │   ├── utils/       # Utility functions
│   │   └── App.js       # Main app component
│   └── package.json
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/fitcore
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
NODE_ENV=development
```

4. Start the backend server:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the frontend development server:
```bash
npm start
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Workouts
- `GET /api/workouts` - Get user workouts
- `POST /api/workouts` - Add new workout
- `PUT /api/workouts/:id` - Update workout
- `DELETE /api/workouts/:id` - Delete workout

### Diet
- `GET /api/diet` - Get user meals
- `POST /api/diet` - Add new meal
- `PUT /api/diet/:id` - Update meal
- `DELETE /api/diet/:id` - Delete meal

### Water
- `GET /api/water/today` - Get today's water intake
- `POST /api/water` - Update water intake
- `POST /api/water/add-glass` - Add one glass

### Streaks
- `GET /api/streaks` - Get user streaks
- `POST /api/streaks/check-badges` - Check for new badges

### Upload
- `POST /api/upload` - Upload single image
- `POST /api/upload/multiple` - Upload multiple images

## Usage

1. **Register/Login**: Create an account or login with existing credentials
2. **Dashboard**: View your daily stats and weekly analytics
3. **Workouts**: Log your workouts with duration, calories, and images
4. **Diet**: Track your meals and calorie intake with food images
5. **Water**: Monitor your daily water consumption
6. **Streaks**: View your progress streaks and earned badges
7. **Meal Planner**: Plan your meals for the week ahead

## Features in Detail

### Dark Theme
- Primary background: Black (#000000)
- Secondary backgrounds: Dark grey shades (#111111, #1a1a1a, #2a2a2a)
- Accent colors: Neon blue (#3a08f1) and neon green (#00ff7f)
- Consistent spacing and rounded corners

### Image Uploads
- Profile pictures, workout images, and food photos
- Automatic image optimization and storage
- Support for common image formats (JPEG, PNG, GIF)

### Analytics & Charts
- Weekly workout duration charts
- Daily calorie intake breakdowns
- Water intake progress tracking
- Streak visualization

### Responsive Design
- Mobile-first approach
- Optimized for all screen sizes
- Touch-friendly interface

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support or questions, please open an issue in the GitHub repository.

---

Built with ❤️ using the MERN stack
