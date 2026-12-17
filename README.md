# IoT and PLC-Based Smart Water Management System

## Project Overview

This project focuses on developing smart water management solutions using **Internet of Things (IoT), ESP32, and Programmable Logic Controller (PLC) technologies**. The system is designed to monitor water usage, provide real-time information, and support efficient water resource management.

The project consists of two independent applications:

1. **Agricultural Water Management System**
2. **City Water Supply Management System**

Both systems use wireless communication and embedded monitoring interfaces to display field or household water-related information.

---

## 1. Agricultural Water Management System

### Overview

The Agricultural Water Management System is designed to monitor water usage and important field parameters in agricultural environments.

The system receives field information through Wi-Fi communication and displays the collected data on an ESP32-based TFT display. It supports monitoring of irrigation and drainage conditions and indicates the reported pump status.

### Key Features

- Field-level water monitoring.
- Soil moisture monitoring.
- pH value monitoring.
- Irrigation and drainage status indication.
- Wireless data reception using ESP32 Wi-Fi.
- TFT-based real-time parameter display.
- Pump-status indication using LEDs.
- HTTP-based communication between monitoring units.

### Monitored Parameters

| Parameter | Purpose |
|---|---|
| Water level | Displays the reported field water level |
| Soil moisture | Displays soil moisture readings |
| pH | Displays the received pH value |
| Pump status | Indicates the reported pump ON/OFF state |
| Field number | Identifies the monitored field |

### System Operation

1. Field-related parameters are received through an HTTP endpoint.
2. The ESP32 processes the received values.
3. The TFT display updates the water level, moisture, and pH readings.
4. Irrigation or drainage status can be displayed using dedicated screen graphics.
5. LEDs indicate the received pump status.
6. Wi-Fi connection status is monitored and displayed.

### Communication Interface

The ESP32 hosts an HTTP server with the following endpoint:

`/set`

Supported parameters:

- `level` – water level
- `pump` – pump status (`on` or `off`)
- `ph` – pH reading
- `moisture` – soil moisture reading
- `status` – irrigation or drainage status

Example request:

`http://<ESP32-IP>/set?level=25&pump=on&ph=6&moisture=45&status=irrigation`

---

## 2. City Water Supply Management System

### Overview

The City Water Supply Management System is designed to monitor household water consumption and display the corresponding water charges.

The system receives household water consumption and billing information through Wi-Fi communication. An ESP32 processes the received information and displays the consumption and price on a TFT screen.

The objective is to support transparent water usage monitoring and consumption-based billing.

### Key Features

- Household-wise water consumption monitoring.
- Wireless data communication using ESP32.
- Water consumption display in litres.
- Water charge display in Indian Rupees.
- Individual household identification.
- TFT-based monitoring interface.
- HTTP-based data reception.

### Monitored Parameters

| Parameter | Purpose |
|---|---|
| House number | Identifies the household |
| Water consumed | Displays household water consumption in litres |
| Water price | Displays the corresponding water charge |
| Wi-Fi status | Indicates network connectivity |

### System Operation

1. Water consumption and billing information are received through an HTTP request.
2. The ESP32 processes the received household information.
3. The TFT display updates the household number.
4. Water consumption is displayed in litres.
5. The corresponding water charge is displayed in Indian Rupees.
6. Wi-Fi connectivity is monitored and indicated on the display.

### Communication Interface

The ESP32 hosts an HTTP server with the following endpoint:

`/set`

Supported parameters:

- `house` – household identification number
- `consumed` – water consumed in litres
- `price` – water charge in rupees

Example request:

`http://<ESP32-IP>/set?house=3&consumed=250&price=125`

---


## Technologies Used

| Technology | Application |
|---|---|
| ESP32 | Embedded monitoring and Wi-Fi communication |
| PLC | Industrial automation and water management integration |
| IoT | Wireless monitoring and data exchange |
| TFT Display | Local monitoring interface |
| Wi-Fi | Communication between system components |
| HTTP Server | Receiving monitoring and billing data |
| Embedded C++ | ESP32 firmware development |

## System Architecture

The overall system can be represented as:

```text
         Sensors / Water Meter
                  |
                  v
             PLC / Control
                  |
                  v
          IoT Communication
                  |
               Wi-Fi
                  |
                  v
                ESP32
                  |
                  v
             TFT Display
                  |
                  v
       Monitoring and Information
```

*Note: This is the conceptual system architecture. The supplied ESP32 firmware implements the Wi-Fi HTTP reception and display portions. The PLC and sensor-side integration depend on the complete hardware implementation.*

## Hardware and Software

### Hardware
- ESP32 development board
- TFT display
- Status LEDs
- Water-level and soil-moisture sensing hardware for the agricultural application
- Water consumption measurement hardware for the city application
- PLC and associated control hardware as part of the overall system

### Software
- Arduino IDE
- Embedded C++
- TFT_eSPI library
- ESP32 Wi-Fi library
- WebServer library

## Image Of Projects
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/d0da56aa-9626-4904-ae1d-e70ec0026e5b" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/7b7fdcd7-f96d-426b-97b5-d99fd1cbc914" />
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/7bd984f3-2476-4cda-8684-b55ad5c6fc4a" />
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/e944cb67-2675-4634-9c42-72e25d796b07" />
<img width="872" height="506" alt="image" src="https://github.com/user-attachments/assets/1ba532df-d386-4525-90c5-13030e5577d0" />



## Repository Structure

```text
IoT-PLC-Based-Smart-Water-Management/
│
├── Agricultural-Water-Management/
│   ├── Agricultural_Water_Management.ino
│   ├── fieldlevelonline.h
│   ├── fieldleveloffline.h
│   ├── irrigation.h
│   └── drain.h
│
├── City-Water-Supply-Management/
│   ├── City_Water_Management.ino
│   └── houseimage.h
│
└── README.md
```

## Applications

- Agricultural irrigation monitoring.
- Field water management.
- Household water consumption monitoring.
- Consumption-based water billing.
- Smart-city water distribution management.
- IoT-based water resource management.

## Future Improvements

- Cloud-based water monitoring dashboard.
- Centralized database for historical water consumption.
- Automated billing and payment integration.
- Advanced water leakage detection.
- Remote monitoring and control.
- Improved PLC–IoT communication and fault monitoring.
- Data analytics for water usage optimization.

## Project Objective

To develop IoT-enabled water management solutions that improve water usage visibility, support efficient resource utilization, and provide a foundation for transparent water consumption monitoring and billing.
