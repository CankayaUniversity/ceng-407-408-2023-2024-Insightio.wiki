## 1. Introduction

## 2. System Overview

## 3. System Design

### 3.1. Architectural Design

Insightio's system architecture is conceived to empower a desktop application aimed at providing businesses with crowd and object counting and tracking solutions. This design choice allows the application to run locally on a client's machine, offering enhanced control and direct management of data processing.

The architecture is segmented into three primary layers. The User Interface Layer, also called presentation layer, is tailored for simplicity and ease of use, enabling clients to seamlessly add cameras, configure object classifications, and define specific zones for counting within camera feeds. This layer is developed using desktop application technologies, ensuring a user-friendly experience.

In the Application Logic Layer, the core functionalities of Insightio are housed. This includes the execution of counting and tracking algorithms. It processes the configurations set by the user, managing the intricate interaction between the user interface and the data storage. By handling camera feed processing and object tracking tasks locally, the system ensures prompt response times and reduces dependency on continuous internet connectivity or external servers.

The Data Storage Layer is integral for the secure storage and management of user data, also responsible for interaction with the application layer. This includes client-specific settings such as camera configurations and the statistical data derived from object counting and tracking. The emphasis is on data integrity and security within the local operational environment of the client's desktop application. Insightio mainly stores tracking data, user data, camera configuration, zone definitions and logs.

While the current architecture primarily focuses on local data handling and processing, Insightio envisions the future integration of a central server. This server would primarily be responsible for controlling the licenses of each desktop application. Additionally, while not currently implemented, there's potential for incorporating cloud-based solutions in the future, particularly for data backups and enhanced data accessibility, catering to the evolving needs of the business.

### 3.2. Decomposition Description

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/4488e4b2-e3de-4e99-adc2-4188461d1b31">
</p>

## 4. System Modelling

### 4.4. INS-UC-004: User Account Creation

#### 4.4.1. INS-UC-004 Sequence Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/824f917e-3f01-4364-bc8f-493b23234c38">
</p>

#### 4.4.2. INS-UC-004 Activity Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/fb43cfd7-7230-4df1-a300-70d890965759">
</p>

### 4.5. INS-UC-005: Camera Configuration
#### 4.5.1. INS-UC-005 Sequence Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/cb62cf70-5a79-4c99-8bd3-320b9edcbad7">
</p>

#### 4.5.2. INS-UC-005 Activity Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/7793ae10-d9d6-492e-8759-fc21997beb25">
</p>

## 5. Interface Design

### 5.1. Login

![Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/f6871a26-fc78-47c5-abb0-0435b178bed0)

### 5.2. Dashboard

#### 5.2.1. Example 1

![Dashboard Populated 1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/83aa91cb-1a85-43d1-b833-3a9fce7c7763)

#### 5.2.2. Example 2

![Dashboard Populated 2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/101cdaa4-5e3d-4405-8ad2-647762d945d9)

### 5.3. Account

![Account](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/0ac636b0-89e7-4ba0-aa85-5d7b5372038e)

### 5.4. Camera Configuration

#### 5.4.1. Edit mode off

![Camera Configuration (Add)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/4113320c-ba6d-44c8-9076-75613b35310f)

#### 5.4.2. Edit mode on

![Camera Configuration (Edit)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/a0b293a5-0f10-4403-8875-1f5da3adf27d)

#### 5.4.3. "Draw Zone" modal

![Camera Configuration (Draw Zone)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/3cf7769e-5bac-46aa-b284-6d7f0a3e3dc4)

### 5.5. Settings and Logout Modal

#### 5.5.1. Settings

![Settings](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/808b25aa-1009-4eca-8cbc-509a7870e8dd)

#### 5.5.2. Logout Modal

![Logout Modal](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/4f401848-d3b8-4e26-a725-8fc02e2e6109)

