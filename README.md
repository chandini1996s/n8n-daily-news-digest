# 📰 Automated Daily News Digest using n8n

## Overview

This project automates the process of collecting and emailing daily news headlines.

The workflow fetches the latest news articles from NewsAPI, selects the top 10 headlines, formats them using JavaScript, and sends a clean email digest automatically using Gmail.

## Workflow

Daily Schedule Trigger
→ Fetch Top News (NewsAPI)
→ Split News Articles
→ Select Top 10 Headlines
→ Format Email Content
→ Send Daily News Email

## Features

* Automated daily execution
* NewsAPI integration
* JSON data processing
* JavaScript formatting
* Gmail email delivery
* Easy to customize

## Technologies Used

* n8n
* JavaScript
* NewsAPI
* Gmail
* REST APIs
* JSON

## Screenshots

Screenshots of the workflow and output are available in the `screenshots` folder.

## Future Improvements

* AI-powered news summaries
* Category-based filtering
* Telegram notifications
* Multi-language support

