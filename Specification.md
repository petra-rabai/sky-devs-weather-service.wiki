# Weather Service
## 1. Key concepts you'll need to familiarize yourself with to complete this assignment
- MVVC pattern (or controller-service-repository)
- REST API design
- Programmatically accessing databases - the exact databases used are not explicitly specified, chose a fitting solution for the task at hand
- Dependency injection
- Unit-testing
- Optional, but recommended: Wiremock

## 2. Functional specification
### 2.1. Weather Forecast Aggregation

**Specification:**
- Create a service that fetches 5-day forecasts from OpenWeatherAPI for multiple user-defined locations
- Store each location with a friendly name, geographic coordinates, and optional user notes
- Fetch new forecast data every hour for the locations
- Store the forecast data in a database
- CRUD operations for managing the locations must be present on the exposed API
- Have the actual forecast data exposed over the API:
  - return actual forecast data by location Id
  - return actual forecast data by geographic coordinates (return the nearest location's forecast)
  - return actual forecast data for all the locations - in this case the API response must be paged

### 2.2. Temperature Trend Analysis

**Specification:**
- Analyze temperature patterns across the 5-day forecast period:
  - Calculate daily min/max/average temperatures for each location
  - Calculate day/night averages based on sunrise/sunset times
  - Identify temperature trends (warming, cooling, stable) over the forecast period
  - Detect significant temperature changes (e.g., drops/rises of >5°C in 24hrs)
- Expose these functionalities on the API similarly to the previous task

### 2.3. Historical Comparison

**Specification:**
- Compare current forecast with historical averages for the same dates
- Highlight anomalies (temperatures significantly above/below historical ranges)
- Calculate deviation from historical norms as percentages
- Provide context about whether current weather is typical or unusual
- Flag days as "unusual" when deviation exceeds configurable thresholds (e.g., ±15%)
- Generate insights like "Today is 20% warmer than typical for April 15th"
- Expose these functionalities on the API similarly to the previous tasks

## 3. Non-functional requirements
- Authentication on the exposed API is *not* required at this point
- Implement rate limiting for external API calls (respecting OpenWeather's rate limits)
- Cache where applicable
- Swagger
- Versioned APIs
- Logging
- Handle API failures gracefully with appropriate retry policies
- Keep scalability in mind, e.g. CQRS
- Create sequence diagrams for the exposed API endpoints
- The used frameworks, languages, tools, libraries are not specified. We'd like something modern that is cross-platform though!
  - (If you're using .Net/C#, then I'm _not_ insisting on using MediatR at all)