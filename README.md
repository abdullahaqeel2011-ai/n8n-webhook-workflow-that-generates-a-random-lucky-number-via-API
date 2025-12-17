# n8n-webhook-workflow-that-generates-a-random-lucky-number-via-API
🍀 Random Number / Lucky Number Generator (n8n Workflow)

A lightweight and beginner-friendly n8n automation workflow that generates a random lucky number (1–10) every time a webhook is triggered.
Perfect for demos, learning n8n, API testing, games, or fun micro-services 🚀

✨ Features

🔗 Webhook-based API endpoint

🎲 Generates a random lucky number (1–10)

⚡ Instant JSON response

🧠 Uses JavaScript Code node

🧩 Clean & minimal workflow

🛠 No external APIs required

👶 Beginner-friendly & easy to customize

🔄 Workflow Overview

Webhook Node

Exposes an endpoint: /lucky-number

Triggers the workflow when accessed via browser or API

Code (JavaScript) Node

Generates a random number between 1 and 10

Adds a friendly message with emojis 🍀

Respond to Webhook Node

Sends a structured JSON response back to the client

📦 Sample API Response
{
  "lucky_number": 7,
  "message": "🍀 Your lucky number today is 7"
}

🚀 How to Use

Import the workflow JSON into n8n

Activate the workflow ✅

Open your browser or API client

Hit the webhook URL:

https://your-n8n-domain/webhook/lucky-number


Get your lucky number instantly 🎉

🧩 Use Cases

🎮 Mini games & fun apps

🧪 API testing & demos

📚 Learning n8n workflows

🤖 Automation practice projects

🎁 Daily lucky number feature

🌐 Micro-service examples

🛠 Customization Ideas

🔢 Change number range (1–100, 1–1000, etc.)

🎨 Customize response messages

🌍 Add date/time or user input

📊 Store results in Google Sheets / Airtable

🤖 Integrate with Telegram, WhatsApp, or Slack

📌 Requirements

n8n (self-hosted or cloud)

No external credentials needed ❌

❤️ Why This Workflow?

This project is designed to be:

Simple

Clean

Reusable

Client-ready

Easy to explain & demo

Ideal for showcasing n8n skills on GitHub 💼

📄 License

Licensed for educational and commercial use.

👤 Author

Abdullah Aqeel

AI Automation Engineer | Software Quality Assurance Engineer (SQAE)
