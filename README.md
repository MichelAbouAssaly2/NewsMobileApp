# NewsMobileApp
Simple News Mobile App made for a test 
GNews App
This is a simple news application built with Nuxt (Vue 3) that fetches articles from the GNews API. The project is intended to be used as a mobile application through Capacitor, and it can also be run in the browser for development and demonstration.

Overview
The app allows users to search for news articles by keyword and view basic information such as the article title, source, and publication date.
The GNews API is accessed through a server-side Nuxt API route so the API key is never exposed in the frontend.

Tech Stack
Nuxt (Vue 3) Node.js GNews API Capacitor (iOS and Android)

Mobile App Note
The application was implemented as a mobile app using Nuxt and Capacitor, and the native iOS project was generated successfully. Due to a local environment requirement for an iOS simulator runtime update, the app is demonstrated using the web version. The web and mobile versions use the same codebase, and the iOS project is ready to run once the simulator runtime is available.

Features
Search for news articles by keyword Display article title, source, and publication date Open full articles in an external browser Server-side API proxy to protect the GNews API key
Note: On the GNews free plan, articles may be delayed depending on plan limitations.

Requirements
Node.js version 20 or higher npm A GNews API key

Setup
Install dependencies
npm install
Environment variables
Create a .env file in the project root:
GNEWS_API_KEY=YOUR_GNEWS_API_KEY
The .env file is ignored by Git.

Running the App (Web)
Start the development server:
npm run dev
Open the app at:
http://localhost:3000

API Test
You can test the server API directly in the browser:
http://localhost:3000/api/news?q=apple

API Handling
The frontend does not call the GNews API directly. All requests go through a Nuxt server endpoint at /api/news, which securely attaches the API key on the server.

Mobile App with Capacitor
The project includes Capacitor configuration for mobile deployment.
Add the iOS platform:
npm install @capacitor/ios npx cap add ios npx cap sync ios
Open the project in Xcode:
npx cap open ios
If no simulator devices are available, the iOS runtime must be installed in Xcode under Settings and Platforms.

Project Structure
app/pages/index.vue Main user interface
server/api/news.get.ts Server-side API route
nuxt.config.ts Nuxt configuration
.env Environment variables (not committed)

Notes
This project focuses on functionality and application structure. The same codebase can be deployed to Android with minimal changes.
