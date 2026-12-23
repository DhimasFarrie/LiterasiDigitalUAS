# Agrisense-AI — IoT-Based Smart Agriculture & AI Irrigation System

**Agrisense-AI** is an intelligent agriculture monitoring and irrigation system that integrates Internet of Things (IoT) technology and Machine Learning to support automated plant watering decisions.

The system combines environmental sensor monitoring with a machine learning classification model to analyze soil moisture, temperature, air humidity, and light intensity. Based on the sensor readings, the system generates irrigation recommendations to support more efficient water management.

The backend is developed using Python and Flask, with MySQL for sensor data storage and a Random Forest Classifier for irrigation recommendations.

## Key Features

### 1. Environmental Monitoring
- Collect environmental data from IoT sensors.
- Monitor temperature and air humidity.
- Monitor soil moisture levels.
- Monitor light intensity.
- Retrieve the latest sensor readings through a REST API.

### 2. AI-Based Irrigation Recommendation
- Integrate a trained Random Forest classification model.
- Analyze four environmental parameters:
  - Soil Moisture
  - Temperature
  - Air Humidity
  - Light Intensity
- Generate irrigation recommendations based on sensor readings.
- Load the trained model using Joblib.

### 3. Sensor Data Management
- Store sensor readings in a MySQL database.
- Retrieve the latest recorded sensor information.
- Track environmental measurements and pump status.
- Provide structured JSON responses through Flask API endpoints.

### 4. IoT Integration
- Support integration with ESP32-based sensor systems.
- Designed for MQTT-based IoT communication.
- Connect sensor data collection with backend processing and AI-based recommendations.

## System Architecture

```text
       ENVIRONMENT
            |
            v
       IoT Sensors
            |
            v
           ESP32
            |
            v
       MQTT Broker
            |
            v
      Flask Backend
            |
       +----+-----+
       |          |
       v          v
    MySQL      Random Forest
   Database       Model
       |          |
       |          v
       |     Irrigation
       |    Recommendation
       |          |
       +----+-----+
            |
            v
        REST API
            |
            v
      Monitoring Dashboard
```

## Machine Learning Model

Agrisense-AI uses a **Random Forest Classifier** to generate irrigation recommendations based on environmental sensor measurements.

### Input Features

| Feature | Description |
|---|---|
| `soil_moisture_pct` | Soil moisture percentage |
| `temperature_c` | Environmental temperature in Celsius |
| `air_humidity_pct` | Air humidity percentage |
| `light_intensity` | Measured light intensity |

### Model Information

| Component | Details |
|---|---|
| Algorithm | Random Forest Classifier |
| Model Format | Joblib |
| Model File | `agrisense_klasifikasi_siram.joblib` |
| Feature Count | 4 |
| Model Library | Scikit-learn |
| Model Version | 1.6.1 |

The trained model is loaded by the Flask backend and used to predict an irrigation recommendation from the latest sensor readings.

## Dataset

The project includes an IoT dataset containing 37,922 records and 13 columns.

**Dataset:** `IoTProcessed_Data.csv`

### Dataset Attributes

| Attribute | Description |
|---|---|
| `date` | Sensor recording timestamp |
| `tempreature` | Temperature measurement |
| `humidity` | Air humidity measurement |
| `water_level` | Water level measurement |
| `N` | Nitrogen measurement |
| `P` | Phosphorus measurement |
| `K` | Potassium measurement |
| `Fan_actuator_OFF` | Fan OFF status |
| `Fan_actuator_ON` | Fan ON status |
| `Watering_plant_pump_OFF` | Plant watering pump OFF status |
| `Watering_plant_pump_ON` | Plant watering pump ON status |
| `Water_pump_actuator_OFF` | Water pump OFF status |
| `Water_pump_actuator_ON` | Water pump ON status |

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Backend framework and REST API |
| MySQL | Sensor data storage |
| Scikit-learn | Machine learning classification |
| Random Forest | Irrigation recommendation model |
| Pandas | Data processing |
| Job
