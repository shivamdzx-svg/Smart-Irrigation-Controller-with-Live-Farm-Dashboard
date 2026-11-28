AGRI SMART

Smart Irrigation Controller with Live Farm Dashboard

Team Name: LOGIC LEGION
Team Leader: SHIVAM KUMAR
Project Domain: Embedded IoT & Smart Agriculture
Project Category: Hardware + Software + IoT

---

1. Project Overview

AGRI SMART is an IoT-based smart agriculture and automated irrigation system designed to help farmers monitor field conditions and manage irrigation efficiently.

The primary objective of this project is to reduce water wastage, minimize manual effort, and support better irrigation decisions through real-time monitoring and intelligent control.

The system uses an ESP32 microcontroller connected to sensors to collect soil and environmental data. This information is transmitted through Wi-Fi to a web-based dashboard, where users can monitor field conditions, view sensor readings, check pump status, and manage irrigation operations.

AGRI SMART integrates Embedded Systems, IoT, Web Development, Backend Technologies, and Data Visualization into a unified smart farming solution.

2. Problem Statement

Traditional irrigation methods often depend on manual observation and fixed watering schedules. Farmers may not have access to accurate, real-time information about soil moisture and environmental conditions.

This can result in:

- Excessive water consumption.
- Under-irrigation or over-irrigation.
- Increased manual labour.
- Delayed responses to changing weather conditions.
- Difficulty monitoring agricultural fields remotely.

AGRI SMART aims to address these challenges through sensor-based monitoring, automated irrigation logic, and a centralized digital dashboard.

3. Proposed Solution

AGRI SMART provides an intelligent irrigation controller that monitors soil moisture, temperature, humidity, and rain conditions.

The ESP32 collects sensor readings and sends the information to a backend server through Wi-Fi. The dashboard displays the received information in an easy-to-understand format.

When soil moisture falls below a predefined threshold, the irrigation controller can activate the water pump through a relay. Once the required moisture level is reached, the pump can be switched OFF.

Rain detection can also be incorporated into the irrigation logic to help prevent unnecessary watering.

The system is designed to support both automatic irrigation and manual pump control through the dashboard.

4. Hardware Components and Embedded System

The hardware section collects real-world data and manages the irrigation mechanism.

Main Hardware Components:

- ESP32 Development Board: Main microcontroller responsible for sensor communication, processing, control logic, and Wi-Fi connectivity.
- Soil Moisture Sensor (YL-69): Detects the moisture condition of the soil.
- DHT11 Sensor: Measures surrounding temperature and humidity.
- Rain Sensor Module: Detects rain conditions to support irrigation decisions.
- Relay Module: Acts as an electrically controlled switch for the water pump.
- DC Water Pump: Supplies water to plants when irrigation is required.
- Buzzer: Provides audible alerts for important conditions.
- Power Supply and Connecting Wires: Provide electrical power and connections to the system.

The ESP32 firmware is developed using Embedded C/C++ through the Arduino IDE.

5. Embedded System Working

The embedded system continuously reads sensor values and processes them according to predefined conditions.

Working Process:

1. Sensors collect soil and environmental information.
2. The ESP32 reads sensor values through its GPIO and ADC interfaces.
3. The controller evaluates soil moisture and rain conditions.
4. The irrigation logic determines whether watering is required.
5. The relay controls the water pump according to the selected operating mode.
6. Sensor readings and pump status are transmitted to the backend through Wi-Fi.

This process connects the physical irrigation hardware with the digital monitoring platform.

6. Web-Based Live Farm Dashboard

The AGRI SMART dashboard acts as the central monitoring and management interface.

It is designed to provide farmers and administrators with a clear view of field conditions and irrigation activity.

Dashboard Features:

- Live Sensor Monitoring: Displays soil moisture, temperature, humidity, and rain detection readings received from the ESP32.
- Pump Status Monitoring: Displays the current ON/OFF status of the irrigation pump.
- Manual Pump Control: Provides an interface for sending manual irrigation commands.
- Automatic Irrigation Mode: Supports threshold-based irrigation control.
- Soil Moisture Charts: Visualizes moisture readings over time.
- Farm Monitoring: Provides a centralized view of farm and device information.
- Alerts and Notifications: Displays important irrigation and low-moisture warnings.
- Sensor Data History: Supports the storage and review of previously received readings.
- Farmer and Admin Interface: Supports structured user and device management.

The dashboard is developed using HTML5, CSS3, and JavaScript, with a responsive design intended for desktop and mobile screens.

7. Backend and Database Architecture

The backend connects the ESP32 hardware with the web dashboard.

Technology Stack:

- Python
- FastAPI
- REST APIs
- SQLite Database
- SQLModel / SQL
- JSON Data Exchange

The FastAPI backend receives sensor information from the ESP32 through HTTP requests, processes incoming data, and stores relevant records in the database.

The dashboard communicates with backend API endpoints to retrieve sensor readings, display historical information, and send pump-control commands.

The backend architecture also supports user authentication, farmer-related data management, and device-level monitoring.

8. IoT Communication and Data Flow

AGRI SMART uses Wi-Fi communication to connect the ESP32 with the backend server.

Data Monitoring Flow:

ESP32 Sensors → ESP32 Microcontroller → Wi-Fi Network → FastAPI Backend → SQLite Database → Web Dashboard

Irrigation Control Flow:

Web Dashboard → Backend API → ESP32 Device → Relay Module → Water Pump

This two-way communication allows the system to monitor field conditions and manage irrigation operations through the connected platform.

9. Alerts and Farmer Support

AGRI SMART is designed to make important irrigation alerts accessible to farmers, including those who may not own smartphones.

The system includes an audible buzzer alert concept for important field conditions. SMS notifications through an internet-connected messaging service are also planned to support farmers who use basic mobile phones.

This approach aims to make irrigation alerts more accessible and reduce dependence on smartphone-based monitoring.

10. Technologies Used

Hardware and Embedded Technologies

- ESP32
- Soil Moisture Sensor
- DHT11 Temperature and Humidity Sensor
- Rain Sensor
- Relay Module
- DC Water Pump
- Buzzer
- Embedded C/C++

Software and Development Technologies

- Arduino IDE
- HTML5
- CSS3
- JavaScript
- Python
- FastAPI
- SQLite
- SQLModel
- REST APIs
- JSON

11. Key Benefits

- Helps reduce unnecessary water consumption.
- Minimizes manual irrigation effort.
- Enables real-time field monitoring.
- Supports automatic and manual irrigation control.
- Provides centralized sensor data visualization.
- Helps farmers respond to low soil moisture conditions.
- Supports future expansion for multiple farms and devices.
- Integrates embedded hardware with a web-based monitoring platform.

12. Future Scope

AGRI SMART can be expanded with additional technologies and intelligent features, including:

- AWS cloud integration for remote data storage and monitoring.
- AWS IoT Core for scalable device connectivity.
- Cloud-based analytics and historical sensor data.
- AI/ML-based irrigation recommendations.
- Weather API integration.
- Daily water consumption estimation.
- GSM-based SMS alerts for areas with limited internet connectivity.
- A dedicated mobile application for farmers.
- Support for multiple farms, fields, and ESP32 devices.
- Crop-specific irrigation recommendations.

13. Conclusion

AGRI SMART is an integrated Embedded IoT and Smart Agriculture solution that connects physical field sensors, irrigation hardware, backend services, and a live web dashboard.

By combining environmental monitoring with intelligent irrigation control, the project aims to make agriculture more efficient, accessible, and sustainable.

Our vision is to develop a smart farming platform that helps farmers make better irrigation decisions, conserve water, reduce manual work, and adopt modern technology in everyday agriculture.

14. Team Details

Team Name: LOGIC LEGION

Team Leader:

1. SHIVAM KUMAR

Team Members:
2. [Yash raj singh]
3. [Anika singh]

15. GitHub Repository

GitHub Repository: [https://github.com/shivamdzx-svg/Smart-Irrigation-Controller-with-Live-Farm-Dashboard.git]

The repository will provide access to the AGRI SMART project source code, including the ESP32 firmware, frontend dashboard, backend implementation, and related project resources.

It will help reviewers understand the project's architecture, technologies, and implementation.

---

Project Title: AGRI SMART – Smart Irrigation Controller with Live Farm Dashboard
Team: LOGIC LEGION
Team Leader: SHIVAM KUMAR
Domain: Embedded IoT & Smart Agriculture
