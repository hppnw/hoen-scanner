# Hoen Scanner

A Dropwizard microservice that searches for rental cars and hotels by city.

## Requirements

- Java 19 (OpenJDK 19)
- Maven 3.8+

## Running the Application

### 1. Build

```bash
mvn clean package
```

### 2. Run

```bash
java -jar target/hoen-scanner-1.0-SNAPSHOT.jar server config.yml
```

You should see a banner in the logs: **Welcome to Hoen Scanner!**

## Testing with Postman

1. Open Postman and create a new **POST** request
2. URL: `http://localhost:8080/search`
3. Body → Raw → JSON:

```json
{"city": "petalborough"}
```

Also try `"rustburg"` and `"shaleport"`.

## Project Structure

```
src/main/java/com/skyscanner/
├── HoenScannerApplication.java   # Main application entry point
├── HoenScannerConfiguration.java # Dropwizard configuration class
├── Search.java                   # Request model (deserialised from POST body)
├── SearchResult.java             # Response model (serialised to JSON)
└── SearchResource.java           # REST resource — exposes POST /search

src/main/resources/
├── rental_cars.json              # Rental car search results data
└── hotels.json                   # Hotel search results data

config.yml                        # Dropwizard server configuration
```

## API

### `POST /search`

**Request body:**
```json
{ "city": "petalborough" }
```

**Response:**
```json
[
  { "city": "petalborough", "title": "The Grand Petalborough Hotel", "kind": "hotel" },
  { "city": "petalborough", "title": "Petalborough Prestige Cars",   "kind": "rental_car" },
  ...
]
```
