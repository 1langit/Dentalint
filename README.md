
# Dentalint

Dental health android application

> **Disclaimer:** Dentalint provides early screening and education only. It is not a substitute for examination or diagnosis by a dentist.

## About

Dentalint is a dental health application that accompanies users in recognizing and monitoring the condition of their teeth. Through this application, users can detect caries early, monitor their dental condition regularly, learn how to care for their teeth properly, and book appointments with dental clinics.

## Features

Capture, Interactive AR, Daily notes, Chatbot, Blog post, Checkup

<img width="1920" height="1080" alt="dentalint-features" src="https://github.com/user-attachments/assets/f4760675-adbe-414a-8e95-bea2bd365a7d" />

## Screenshots

Login, Home, Notes, Capture, Chatbot

<img width="2780" height="1100" alt="dentalint-screens" src="https://github.com/user-attachments/assets/f9a83686-3741-4875-9725-ba2bf2c0f1d1" />

## Getting Started

### Prerequisites

- Android Studio with JDK 17
- Android SDK 34
- Android 7.0 (API 24) or higher
- Gemini API key
- Firebase project (`app/google-services.json`)

### Installation

1. In Android Studio, select **Get from Version Control** and enter `https://github.com/1langit/Dentalint.git`
2. Place your `google-services.json` in the `app/` folder
3. Add your Gemini API key to `local.properties`:
   ```properties
   GEMINI_API_KEY=your_api_key
   ```
4. Set the backend URL (see [dentalint-be](https://github.com/tantowish/dentalint-be))
5. Wait for Gradle Sync, then click **Run**

## Tech Stack

| Category | Technology |
|---|---|
| Language | Kotlin 2.0.20 |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Dependency Injection | Hilt |
| Networking | Retrofit, Gson, OkHttp Logging Interceptor |
| Local Database | Room |
| Generative AI | Google Gemini (Google AI client SDK) |
| Image Loading | Coil |
| Monitoring | Firebase Analytics, Firebase Crashlytics |

## Related Source

- [Backend API](https://github.com/tantowish/dentalint-be)
- [Landing Page](https://github.com/tantowish/dentalint)
