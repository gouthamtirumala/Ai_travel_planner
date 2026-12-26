# AI Travel Planner

Streamlit + LangChain app that suggests travel options between two places using Google Gemini.

## Features
- Cab, bus, train and flight options
- Estimated price (INR), time and distance
- Recommended mode and best time to travel

## Run
```bash
pip install -r requirements.txt
export GOOGLE_API_KEY=your_key   # PowerShell: $env:GOOGLE_API_KEY="your_key"
streamlit run ai_travel.py
```

> Prices and times are model-generated estimates, not live data.
