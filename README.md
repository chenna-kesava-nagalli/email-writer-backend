# Email Writer Backend

Spring Boot REST API for the Email Writer Assistant. It takes the text of a received email and a chosen tone, sends them to the Google Gemini API, and returns a ready-to-send reply.

## Tech Stack
- Java, Spring Boot, Maven
- Google Gemini API
- Docker
- Deployed on Render

## Features
- REST endpoint that generates tone-based email replies
- Optional backup Gemini model used automatically when the main model is busy
- Rate limit of 10 AI replies per minute per IP address

## API

**POST** `/api/email/generate`
Accepts a JSON body (`EmailRequest`) with the received email text and the selected tone, and returns the generated reply as plain text.

**GET** `/api/email/health`
Returns "Email Writer server is running." Use it to check or wake up the server.

## Run Locally
1. Set the environment variables `GEMINI_URL` and `GEMINI_KEY`
2. Run `./mvnw spring-boot:run`
3. The app starts on port 8080

## Frontend and Extension
- Microsoft Edge Add-ons: https://microsoftedge.microsoft.com/addons/detail/email-writer-assistant/ajchjpbmhjaihohdbnjkgbigfeaonigm
