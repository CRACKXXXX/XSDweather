# CityWeather XML Project

## 1. Description of the App and API
**CityWeather** is a weather monitoring project designed to exchange meteorological data between a mobile application and a remote server via a REST API.

- **The App (CityWeather App)**: Allows users to report local weather conditions (crowdsourcing) and view official forecasts.
- **The API**: Acts as a bridge, receiving user reports (XML) and serving official forecast data (OpenData XML).

## 2. Information Flow
The project defines two main data streams:

1.  **App -> API**: Users send **`app_data.xml`**, which contains:
    -   **User ID**: Who is reporting.
    -   **Location**: City and GPS coordinates.
    -   **Timestamp**: Date and time of the report.
    -   **Observation**: Current temperature, weather condition (e.g., Sunny), and humidity percentage.

2.  **API -> App**: The API retrieves data from an OpenData source (simulated AEMET) to send **`opendata.xml`**:
    -   **Source Info**: AEMET copyright and metadata.
    -   **Location**: City name and province.
    -   **Forecast**: Daily predictions including precipitation probability, sky condition, temperature range (min/max), and wind.

## 3. XML Validation
Both `app_data.xml` and `opendata.xml` are validated against the same XML Schema (**`schema.xsd`**).

**Validation Evidence:**

![XML Validation](validation_screenshot_placeholder.png)
*(Screenshots verifying that both XML files are well-formed and valid against the Schema)*

### Structure Overview
- **`schema.xsd`**: Defines complex types for `AemetRootType` (OpenData) and `AppDataType` (User Reports). It includes restrictions like percentage ranges (0-100) and coordinate patterns.

## 4. Tools Used
1.  **Visual Studio Code**: IDE for code editing.
2.  **XML Tools (VS Code Extension)**: For formatting and validation.
3.  **Git**: Version control system.
4.  **GitHub**: Cloud repository hosting.
5.  **AEMET OpenData**: Source for the official weather data structure.

## 5. How to Run
1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/CityWeather.git
    ```
2.  Navigate to the directory:
    ```bash
    cd CityWeather
    ```
3.  Open the files in an XML editor to verify validation against `schema/schema.xsd`.
