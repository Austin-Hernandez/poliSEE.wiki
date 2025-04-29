# API Documentation

## Purpose:
Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.
Gemini:
- Integrated into FlutterFlow through their Agents feature. 
- Internal Description: summarizes what role the agent is meant to perform to the developer.
- System Message: tells the agent how it should response.
- Request Option: data type of the input (text, image, audio, and/or video)
- Response Type: data type of the output (text, markdown, JSON)
- Preloaded Messages: Simulated requests and responses so that the Agent knows specifically how to respond to specific requests.

GNews: Returns news article URLs based on the 
- URL: https://gnews.io/api/v4/search?q=example&apikey=<key>
- Query Parameters:
  - q
  - lang
  - country
  - max
  - in
  - nullable
  - sortBy

## API Endpoints:
List of API endpoints with descriptions of their purpose.

## Request and Response Formats:
Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.

## Authentication
Description of any authentication mechanisms used (e.g. API keys and how they are managed).