---

# URL Shortener Service

A simple and efficient URL shortener built with Spring Boot, providing REST APIs to shorten URLs and redirect users.

## Features

- Shorten long URLs to compact, shareable links
- Redirect to original URLs using short codes
- Stores data in a database (with Redis support)
- RESTful API endpoints
- Modular and extensible design

## Tech Stack

- Java 17+
- Spring Boot
- Maven
- Redis (for caching)
- Lombok

## Project Structure

- `controller/` — REST API endpoints
- `service/` — Business logic
- `repository/` — Data access layer
- `model/` — Data models (database, request, response)
- `mapper/` — DTO and entity mapping
- `strategy/` — URL encoding strategies

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven
- Redis (optional, for caching)

### Setup

1. Clone the repository:
   ```
   git clone https://github.com/shukla-ashu/url-shortner-service.git
   cd url-shortner-service
   ```

2. Build the project:
   ```
   ./mvnw clean install
   ```

3. Run the application:
   ```
   ./mvnw spring-boot:run
   ```

4. The service will be available at `http://localhost:8080`

### Configuration

Edit `src/main/resources/application.properties` to configure database, Redis, and other settings.

## API Usage

### Shorten a URL

- **POST** `/api/shorten`
- **Request Body:**
  ```json
  {
    "originalUrl": "https://example.com"
  }
  ```
- **Response:**
  ```json
  {
    "shortUrl": "http://localhost:8080/abc123"
  }
  ```

### Redirect

- **GET** `/{shortCode}`  
  Redirects to the original URL.

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Push to your fork and open a Pull Request

## License

MIT

---

You can copy and add this to your GitHub repository’s wiki section.