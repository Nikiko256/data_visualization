# ESP-32 Environmental Data Collection and Visualization System

This project was my Integrated Master's Thesis in department of Informatics and Electronics Engineering ai IHU, and I developed it alongside [Andreas Amoiridis](https://www.linkedin.com/in/andreas-amoiridis-176345442/) 

# The purpose of whole project

The purpose of this project is to transform raw environmental sensor measurements into meaningful and accessible graphical visualizations. The application allows users to remotely monitor environmental conditions, explore historical data, and identify trends through a user-friendly web interface.
The system also supports remote access through Wi-Fi, allowing users to monitor the collected environmental data through the web application.

It consists of 2 parts, the hardware part which contains the transmitter-receiver ESP32, the environmental sensors, LoRa Modules, and software part which contains a fullstack using a relational database. 
The first part was handled by [Andreas Amoiridis](https://www.linkedin.com/in/andreas-amoiridis-176345442/), who built the measurement system using an ESP32 and sensors. You can find his part [here](https://github.com/sidirima/esp32_env_data_acquisistion_system). 

In this repository, you can see how I developed the website and visualized the environmental data.

# Full system block diagram

As we can see, the system consists of 3 entities: 
![alt text]<img width="1118" height="716" alt="Full_project" src="https://github.com/user-attachments/assets/0bf2c722-249a-457d-94f5-29b8581b2009" />

The first one is the **_transmitter_** node with an ESP32, in which are connected all the sensors that receive the environmental data, and a LoRa module. 

The second part of system is **_receiver_** part which is the base station for all transmitted nodes as long as it contains an ESP32 connected to LoRa module too and HTTP protocol. The receiver part collects the data and updates the user for any stage of data collection from a LCD monitor. Then, these data are sent to the website via HTTP requests every time the receiver gets a new data packet. 

Finally, we come to the third part which is the **_website_**. The web application follows a client-server architecture,
separated into three main components: Backend, Web API,
and Frontend.

### Backend

- **Remote Database:** Stores and manages environmental
  sensor measurements.
- **Business Logic:** Handles data retrieval, processing,
  and communication with the database.

### Web API

The Web API acts as an intermediary between the frontend
and the backend, enabling communication and data exchange
between the two components.

### Frontend

- **User Interface (UI/UX):** Provides a user-friendly
  environment for accessing environmental data.
- **Data Visualization:** Presents sensor measurements
  through interactive charts and graphs.
- **Data Export:** Allows users to export environmental
  measurements in CSV format for further analysis.

This architecture ensures separation of responsibilities,
maintainability, and efficient communication between
the application components. 

# Features

- Dynamic data visualization through charts and graphs
- MySQL database integration
- Historical data exploration
- Remote environmental monitoring
- Frontend and backend communication

# Technologies Used

- **HTML** - Web page structure
- **CSS** - Styling and layout
- **JavaScript** - Data visualization and interactivity
- **PHP** - Backend logic and database communication
- **MySQL** - Data storage and management
- **SQL** - Data retrieval and filtering

# Application Workflow

1. Environmental measurements are stored in MySQL.
2. PHP retrieves data using SQL queries.
3. Data is processed and passed to the frontend.
4. JavaScript generates graphical visualizations.
5. Users monitor and analyze the collected measurements.

# Skills Demonstrated

- Full-stack web development
- Database integration
- Data processing
- Data visualization
- SQL querying
- Frontend development

# Project Scope

This repository focuses on the web development and
data visualization components of a broader IoT-based
environmental monitoring system.

