# AI Sentiment Analyzer (.NET 8 + Azure Cognitive Services)

A minimal ASP.NET Core MVC app that analyzes sentiment using **Azure Text Analytics**.

## Features
- Text sentiment analysis (Positive/Neutral/Negative + confidence scores)
- Clean, responsive UI
- Ready for Azure App Service deployment

## Quick Start
1. Create a Language resource in Azure (Cognitive Services → Language).
2. Copy Endpoint and Key to appsettings.json.
3. Run locally:
   ```
   cd src/AIAnalyzer.Web
   dotnet restore
   dotnet run
   ```
