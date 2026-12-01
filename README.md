# Clean News Global 📰

**Clean News Global** is a Flutter-based news application that brings news discovery, personalized reading, and multilingual accessibility together in one place. Users can browse news articles, explore different categories, save articles for later, and enjoy additional features such as text-to-speech and AI-powered article summaries.

## ✨ Features

- **News Browsing:** Discover news articles across multiple categories, including Indian and international news.
- **Multilingual Support:** Access news in multiple regional languages.
- **Article Reading:** Open and read complete articles through the app or browser.
- **Saved Articles:** Bookmark articles and revisit them later.
- **User Authentication:** Register and log in with email verification.
- **AI Article Summaries:** Generate concise summaries of news articles using Firebase AI Logic.
- **Text-to-Speech:** Listen to article content and summaries.
- **Weather and Location:** Access location-based weather information using Geolocator and weather API integration.
- **Theme Support:** Customize the reading experience with theme preferences.
- **Profile and Settings:** Manage account details and application preferences.
- **Notifications:** Dedicated notification interface for app updates and alerts.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Flutter & Dart | Cross-platform application development |
| Firebase Authentication | User registration and login |
| Cloud Firestore | Cloud data storage |
| Firebase AI Logic | AI-powered article summaries |
| Firebase App Check | Application verification |
| Firebase Cloud Messaging | Push notification support |
| HTTP | API requests and data fetching |
| Geolocator | Location services |
| Flutter TTS | Text-to-speech functionality |
| SQLite (sqflite) | Local data storage |
| Google Fonts | Typography |
| URL Launcher | Opening external article links |
| WebView Flutter | In-app web content |
| Flutter Dotenv | Environment configuration |

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Flutter SDK compatible with the project's Dart SDK constraint
- Dart SDK (included with Flutter)
- Git
- Visual Studio Code or Android Studio
- A Firebase project configured for your target platform

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Spandana1912/Clean-news-global.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Clean-news-global
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```


4. Create your local environment file:

   ```bash
   copy .env.example .env
   ```

   Open `.env` and replace the placeholder with your own `NEWS_API_KEY`.

   Configure Firebase for your target platform before running the app.


5. Run the application:

   ```bash
   flutter run
   ```

## 📱 Supported Platforms

The project includes Flutter platform configuration for Android, iOS, Web, Windows, macOS, and Linux. Actual feature availability may vary by platform.

## 🔐 Configuration

This project uses Firebase services and environment-based configuration.

Before running the application, configure your own Firebase project and provide the required environment values. Do not commit private API keys, credentials, or service-account files to the repository.

## 👩‍💻 Author

**Spandana Pabolu**

B.Tech Computer Science and Engineering

GitHub: [Spandana1912](https://github.com/Spandana1912)

---

*Built with Flutter and Firebase.*
