# Exposr - AI-Powered Meal Analyzer 🍽️

Exposr is a modern, light-themed mobile application built with React Native and Expo that helps users make informed food choices through AI-powered meal analysis. Inspired by [Exposr.app](https://exposr.app/), this app provides comprehensive food scanning, ingredient analysis, health scores, and nutritional information.

## 🌟 Features

### Core Functionality
- **📸 Camera-Based Meal Scanning**: Take photos of your meals using the device camera
- **🤖 AI-Powered Analysis**: Uses OpenAI GPT-4 Vision to analyze food images
- **📊 Comprehensive Nutrition Info**: Get detailed nutritional breakdown including:
  - Food items identification
  - Calorie estimates
  - Macronutrients (protein, carbs, fats)
  - Ingredient analysis
  - Health scores (1-10 rating)
  - Health tips and recommendations
  - Healthier alternative suggestions
- **📱 Modern Light Theme**: Clean, minimal design optimized for light mode
- **📈 Meal History**: Track your analyzed meals over time
- **⚙️ User Settings**: Customize your experience

### Design Features
- **Light Theme First**: Clean, modern light color scheme
- **Responsive UI**: Optimized for all screen sizes
- **Smooth Animations**: Polished user experience
- **Accessible Design**: Clear typography and contrast

## 🎨 Design System

### Theme
The app uses a comprehensive design system with:

- **Primary Colors**: Indigo (#4F46E5) - Clean, professional
- **Secondary Colors**: Emerald (#10B981) - Health & wellness
- **Accent Colors**: Amber (#F59E0B) - Attention/warnings
- **Light Theme**: Default theme with white backgrounds and dark text
- **Typography**: Modern, readable font system
- **Spacing**: Consistent spacing scale (xs, sm, md, lg, xl, xxl, xxxl)
- **Shadows**: Subtle elevation for depth

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- Expo CLI
- iOS Simulator (for iOS) or Android Emulator (for Android)
- OpenAI API Key (for meal analysis)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd exposr
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   EXPO_PUBLIC_OPENAI_API_KEY=your_openai_api_key_here
   ```

4. **Start the development server**
   ```bash
   npx expo start
   ```

5. **Run on your preferred platform**
   - Press `a` for Android
   - Press `i` for iOS
   - Press `w` for Web
   - Scan QR code with Expo Go app on your device

## 📱 App Structure

### Screens
- **Welcome** (`/welcome`): Onboarding screen with app introduction
- **Login** (`/login`): User authentication (demo mode available)
- **Home** (`/home`): Main dashboard with quick actions
- **Camera** (`/`): Camera interface for meal scanning
- **Result** (`/result`): Detailed meal analysis results
- **History** (`/history`): Past meal analyses
- **Settings** (`/settings`): User preferences and account settings
- **Instructions** (`/instructions`): How-to guide for best results

### Components
- **Button**: Reusable button component with multiple variants
- **Card**: Elevated card component for content containers
- **LoadingSpinner**: Loading indicator for async operations

### Contexts
- **AuthContext**: User authentication state management
- **PhotoContext**: Photo data management across screens

## 🔧 Configuration

### OpenAI API Setup
1. Get your API key from [OpenAI Platform](https://platform.openai.com/)
2. Add it to your `.env` file as `EXPO_PUBLIC_OPENAI_API_KEY`
3. The app uses GPT-4 Vision model for image analysis

### Demo Mode
The app includes a demo login mode for testing:
- Email: `demo@exposr.com`
- Password: `demo123`
- Or use any email/password combination

## 📝 Recent Changes & Updates

### Theme Migration to Light Mode (Latest Update)

#### 1. **Theme System Update** (`constants/theme.ts`)
   - **Changed**: Default theme from dark to light
   - **Updated**: Brand colors optimized for light theme
   - **Impact**: All screens now use clean, modern light theme by default
   - **Details**:
     - Primary color: #4F46E5 (Indigo)
     - Secondary color: #10B981 (Emerald)
     - Background: White (#FFFFFF)
     - Text: Dark gray (#111827)

#### 2. **Enhanced Meal Analysis** (`app/result.js`)
   - **Added**: Comprehensive analysis prompt with structured format
   - **Enhanced**: AI now provides:
     - Detailed food item identification
     - Complete nutritional breakdown
     - Ingredient analysis (additives, seed oils, artificial ingredients)
     - Health score (1-10 rating)
     - Actionable health tips
     - Healthier alternative suggestions
   - **Improved**: Visual display with health score badge
   - **Increased**: Token limit from 500 to 800 for more detailed responses

#### 3. **Bug Fixes**
   - **Fixed**: Missing `NeutralColors` import in `app/index.js`
   - **Resolved**: ReferenceError for NeutralColors.black in camera screen

#### 4. **UI Component Compatibility**
   - **Verified**: All UI components (Button, Card) work seamlessly with light theme
   - **Confirmed**: All screens properly use `currentTheme` for consistent theming

### Design Philosophy
The app follows Exposr.app's design principles:
- **Light & Clean**: Minimal, uncluttered interface
- **Health-Focused**: Colors and design elements emphasize wellness
- **User-Centric**: Intuitive navigation and clear information hierarchy
- **Informative**: Detailed analysis helps users make better food choices

## 🛠️ Technology Stack

- **Framework**: React Native with Expo
- **Routing**: Expo Router (file-based routing)
- **AI Integration**: OpenAI GPT-4 Vision API
- **State Management**: React Context API
- **Styling**: React Native StyleSheet
- **Camera**: Expo Camera
- **TypeScript**: Type-safe development

## 📦 Dependencies

### Core Dependencies
- `expo`: ~54.0.23
- `react`: 19.1.0
- `react-native`: 0.81.5
- `expo-router`: ~6.0.14
- `expo-camera`: ~17.0.9
- `openai`: ^6.8.1

### UI & Navigation
- `react-native-safe-area-context`: ~5.6.0
- `react-native-gesture-handler`: ~2.28.0
- `react-native-reanimated`: ~4.1.1

## 🧪 Development

### Available Scripts
- `npm start`: Start Expo development server
- `npm run android`: Start on Android emulator
- `npm run ios`: Start on iOS simulator
- `npm run web`: Start web version
- `npm run lint`: Run ESLint

### Code Structure
```
exposr/
├── app/                 # Screen components (file-based routing)
│   ├── index.js        # Camera screen
│   ├── welcome.js      # Welcome screen
│   ├── login.js        # Login screen
│   ├── home.js         # Home dashboard
│   ├── result.js       # Analysis results
│   ├── history.js      # Meal history
│   ├── settings.js     # Settings
│   └── instructions.js # Instructions
├── components/          # Reusable components
│   └── ui/             # UI components (Button, Card, etc.)
├── contexts/           # React contexts (Auth, Photo)
├── constants/          # Theme and constants
│   └── theme.ts       # Design system
└── assets/            # Images and static files
```

## 🎯 Future Enhancements

Potential features for future development:
- [ ] Dark mode toggle
- [ ] Barcode scanning for packaged foods
- [ ] Meal planning and tracking
- [ ] Social sharing of meal analyses
- [ ] Personalized dietary recommendations
- [ ] Integration with health apps
- [ ] Offline mode with cached analyses
- [ ] Multi-language support

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is private and proprietary.

## 🙏 Acknowledgments

- Inspired by [Exposr.app](https://exposr.app/)
- Built with [Expo](https://expo.dev/)
- Powered by [OpenAI](https://openai.com/)

## 📞 Support

For issues, questions, or feature requests, please open an issue on the repository.

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Theme**: Light Mode (Default)
