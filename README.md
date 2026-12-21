# Stock Dashboard
Live demo: https://share-market-five.vercel.app
Stock market dashboard backend built with Java and Spring Boot. Built by Shaik Mahamood and Umar Farooq.
## Tech Stack
Java 17, Spring Boot, Spring Web, Spring Data JPA, PostgreSQL, Finnhub API, Docker
## Features
- Stock quote lookup by symbol
- Save and load stock data
- Market summary and stock list endpoints
## API Endpoints
POST /stock, GET /quote/{symbol}, GET /save/{symbol}, GET /load, GET /summary, GET /stocks
## Setup
Set environment variables SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME, SPRING_DATASOURCE_PASSWORD, FINNHUB_API_KEY, PORT. Run ./mvnw spring-boot:run
