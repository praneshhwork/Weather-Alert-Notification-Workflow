# 🌦️ Weather Alert Notification Workflow using n8n

An automated weather monitoring and notification system built using **n8n, Weather API, HTTP Request, and Email Notifications**.

This workflow automatically fetches weather information, checks weather conditions against predefined thresholds, and sends notifications when specific weather alerts are triggered.

## 📌 Project Overview

Checking weather conditions manually every day can be inconvenient.

This project automates weather monitoring using n8n. It periodically retrieves weather information through an API, analyzes the returned data, and evaluates conditions such as temperature, rainfall, and severe weather.

When the weather meets predefined alert conditions, the workflow automatically sends an email notification.

## ✨ Features

- 🌡️ **Temperature Monitoring** – Tracks current temperature.
- 🌧️ **Rain Detection** – Monitors rainfall conditions.
- ⛈️ **Weather Condition Monitoring** – Identifies specific weather conditions.
- 🔄 **Automated Scheduling** – Runs at predefined intervals.
- 🌐 **Weather API Integration** – Fetches weather information automatically.
- 📧 **Email Notifications** – Sends alerts when conditions are met.
- ⚡ **Conditional Logic** – Uses IF nodes to determine when notifications should be triggered.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Weather API | Weather data collection |
| HTTP Request | API integration |
| Schedule Trigger | Automated execution |
| IF Node | Weather condition evaluation |
| JavaScript | Data processing (if required) |
| Gmail / Email | Alert notifications |
| JSON | API response handling |

## 🔄 Workflow Architecture

The automation follows these steps:

1. **Schedule Trigger** – Starts the workflow automatically at scheduled intervals.
2. **HTTP Request** – Sends a request to the weather API.
3. **Weather Data Processing** – Extracts relevant weather information.
4. **IF Node** – Checks temperature, rainfall, or other predefined weather conditions.
5. **Condition Matching** – Determines whether an alert should be triggered.
6. **Email Notification** – Sends an alert when the weather conditions meet the specified criteria.

## 🌡️ Weather Alert Conditions

The workflow can be configured with custom weather thresholds.

| Weather Parameter | Example Alert Condition |
|---|---|
| Temperature | Above 35°C |
| Rainfall | Heavy rainfall detected |
| Weather | Thunderstorm detected |
| Wind Speed | Above 40 km/h |

*Note: These are example thresholds and can be adjusted according to your requirements and weather API.*

## 📥 Example Weather API Response

The weather API returns information in JSON format.

Example:

```json
{
  "location": "Chennai",
  "temperature": 37,
  "humidity": 65,
  "wind_speed": 25,
  "weather_condition": "Sunny",
  "rainfall": 0
}
```

## 📢 Example Alert Notification

**Subject:** ⚠️ Weather Alert – High Temperature

**Message:**

Weather Alert!

A high-temperature condition has been detected.

- Location: Chennai
- Temperature: 37°C
- Humidity: 65%
- Weather: Sunny

Please take necessary precautions.

## ⚙️ Requirements

Before running this project, make sure you have:

- An n8n instance (self-hosted or cloud).
- Access to a weather API.
- An API key, if required by your weather provider.
- Gmail or email credentials configured in n8n.
- Basic knowledge of API requests and JSON.

## 🚀 Installation & Setup

### Step 1: Create an n8n Workflow

1. Open your n8n instance.
2. Create a new workflow.
3. Add a **Schedule Trigger** node.
4. Configure the execution interval (e.g., every hour).

### Step 2: Configure the Weather API

1. Add an HTTP Request node.
2. Select `GET` as the HTTP method.
3. Enter your weather API endpoint.
4. Configure the required API key and location parameters.
5. Execute the node to retrieve weather data.

### Step 3: Process Weather Data

Extract the required information from the API response, such as:

- Temperature
- Humidity
- Rainfall
- Wind speed
- Weather condition

### Step 4: Configure IF Node

Add an IF node to evaluate weather conditions.

Example:

```javascript
temperature > 35
```

Configure additional conditions for rainfall, wind speed, or severe weather if required.

### Step 5: Configure Email Notifications

1. Add an Email Send or Gmail node.
2. Connect your email credentials.
3. Configure the recipient email address.
4. Add the weather alert details to the email subject and body.

### Step 6: Test and Activate

1. Execute the workflow manually.
2. Verify the weather API response.
3. Test the IF node using different weather conditions.
4. Confirm that email notifications are delivered.
5. Activate the workflow for automated monitoring.

## 📂 Project Structure

```text
Weather-Alert-Notification/
│
├── README.md
├── weather-alert-workflow.json
│
└── screenshots/
    ├── workflow.png
    ├── weather-api-response.png
    └── email-alert.png
```

## 🎯 Use Cases

- Daily weather monitoring.
- Rainfall notifications.
- High-temperature alerts.
- Severe weather warnings.
- Agricultural weather monitoring.
- Travel and outdoor activity planning.
- Automated weather reporting.

## 📈 Future Improvements

- Integrate Telegram notifications.
- Monitor multiple locations.
- Add AI-powered weather summaries.
- Send daily weather reports.
- Integrate Google Sheets for weather history.
- Add automated alerts for extreme weather conditions.
- Create a weather monitoring dashboard.

## 👨‍💻 Author

Created as a hands-on **n8n Workflow Automation Project**.

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub!

---

**Built with ❤️ using n8n Automation.**
