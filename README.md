Weather Forecast Assistant Agent with Claude

This agent pulls UK three‑hourly weather forecasts using the Met Office Weather DataHub API. The agent takes any UK place name, converts it to latitude/longitude, and displays the forecast in a readable format.


🌦 Features
Search weather by any UK location (e.g., Watford, “near London”)

- Automatic geocoding to latitude/longitude
- Builds correct Met Office three‑hourly forecast URLs
- Handles missing API keys and API errors gracefully
- Clean, readable output

📦 Requirements
Python 3.9+ 

Packages:
boto3>=1.34.0
requests>=2.31.0
Pillow>=10.0.0

🔑 Environment Variables
The agent requires a valid Met Office API key, this can be requested from https://datahub.metoffice.gov.uk/
Set the following environment variable:

METOFFICE_API_KEY=your_real_key_here

⚠️ Important: This agent won't work without a valid API key. 

Happy Weather Building! 
