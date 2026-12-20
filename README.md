# Weather App

Simple weather lookup web app built with vanilla HTML, CSS, and JavaScript using the OpenWeather REST API.

- **Live Demo:** https://khusniddin-iskandarov-weather.vercel.app

## Features
- Search current weather by city name
- Fetches live weather data from OpenWeather API using `fetch` and `async/await`
- Displays temperature, weather description, and matching icon

## Tech Stack
- HTML5
- CSS3
- JavaScript (ES6+, Fetch API, `async/await`)
- OpenWeather REST API

## Note on API Key
Because this is a static client-side demo, the API request is currently called from the browser. For production apps, API keys should be kept in server-side environment variables (for example, via a Vercel Serverless Function).
