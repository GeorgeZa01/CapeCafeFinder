☕ Location and Cafe Finder (3km Radius)
This is a modern, single-file web application designed to help users quickly locate nearby coffee shops and cafes within a 3km radius of their current location or a manually entered address. It leverages mapping services (OpenStreetMap via Leaflet), real-time search data powered by the Gemini API/Google Search, and persistent, community-driven user reviews using Google Cloud Firestore.

✨ Features
🌐 Real-Time Location: Automatically detects the user's location via the browser's Geolocation API.

📍 Address Geocoding: Allows users to manually enter an address, which is then converted into map coordinates using the Gemini API for precise location overriding.

🗺️ 3km Radius Search: Queries the Overpass API (OpenStreetMap data) to find all cafes within a 3,000-meter range of the search point.

⭐ Dual Review System:

External Reviews: Fetches summarized public ratings (e.g., Google Reviews) using the Gemini API with Google Search grounding for up-to-date information.

User Reviews: Enables users to submit their own 1-5 star ratings and comments, stored and aggregated in real-time using Firestore.

🔗 Directions Integration: Provides a button to open Google Maps directions (walking mode) from the user's location to the selected cafe.

🎨 Responsive Design: Built using Tailwind CSS for a clean, mobile-friendly interface.

💻 Technical Architecture
This application is built as a single, self-contained HTML file, adhering to modern web development standards by including all necessary markup, styling, and logic.

Technology Stack
Component

Technology

Purpose

Frontend

HTML5, JavaScript (ES6+), CSS

Core structure and logic.

Styling

Tailwind CSS

Utility-first framework for responsive design.

Mapping

Leaflet.js

Interactive map display.

Places Data

Overpass API

Accesses OpenStreetMap data for cafe locations.

Backend/Auth/DB

Firebase (Auth & Firestore)

User authentication, real-time user review storage.

AI/LLM Integration

Gemini API (gemini-2.5-flash)

1. Geocoding addresses. 2. Fetching external review summaries via Search grounding.

Data Flow
Location Input: The user's location (Geolocation or Gemini-geocoded address) is determined.

Cafe Search: Coordinates are sent to the Overpass API to retrieve cafe data within a 3km circle.

Review Processing (Parallel):

For each cafe, an API call is made to Gemini with Google Search grounding to find and summarize its external ratings and review counts.

A real-time listener (onSnapshot) is set up with Firestore to aggregate and display community-submitted user reviews for the cafe.

Display: Cafes are rendered on the Leaflet map and listed in the results section, showing distance, external ratings, and user-submitted ratings.

Review Submission: When a user submits a review, the data (cafeId, userId, rating, comment) is written to a shared Firestore collection.

🚀 Setup and Deployment
This application is designed to run within a Google Canvas environment, which automatically provides the necessary authentication tokens and API keys.

Running Locally (or in a Canvas Environment)
Since this application relies on specific environment variables (__app_id, __firebase_config, __initial_auth_token, and the implicit availability of the Gemini API key in the fetch calls), it must be deployed where these variables are correctly injected.

Save the file: Save the provided code as location_tracker.html.

Environment Setup: Ensure your hosting environment is configured to provide the following global variables for the JavaScript module:

__app_id (string)

__firebase_config (JSON string)

__initial_auth_token (string)

Note: The Gemini API Key is assumed to be provided by the runtime environment and is left as an empty string (const API_KEY = "";) in the code.

Initialize Firebase/Auth: The module script automatically initializes Firebase, attempts to sign in the user via the custom token, or falls back to anonymous sign-in, and sets up the Firestore listener paths.

Firestore Data Path
User reviews are stored in the following public collection path, allowing all authenticated users to share and view community ratings:

/artifacts/{__app_id}/public/data/user_cafe_ratings

🛠️ Usage
Launch the application. Wait for the "Auth Status" to show "Logged in."

Search:

Option 1 (Recommended): Click the "Search for Cafes" button to use your browser's current location.

Option 2 (Override): Enter a street address into the input field and then click "Search for Cafes".

View Results: The map will center on your location, and a list of nearby cafes will appear below.

Review: Click the "Review" button next to a cafe (or in its map popup) to submit your own community rating.

Navigate: Click "Get Directions" to open a new tab with walking directions to the cafe.