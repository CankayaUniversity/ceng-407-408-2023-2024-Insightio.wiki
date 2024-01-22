## 1. Introduction
The Insightio platform provides crowd/object counting and tracking solutions for businesses. Users have the capability to create an account, obtain a commercial license, set up cameras, and define classes for monitored objects. This section explains the system design and user perspective of Insightio.
### 1.1. Purpose
Software Design Document provides a comprehensive overview of the architecture and system design of the Insightio application. In this document, functionality and system design are explained from the user's perspective. Its purpose is to offer users a holistic view.
### 1.2. Definitions
<html>
<head>
	
	
</head>
<body lang="en-US" link="#000080" vlink="#800000" dir="ltr">
<dl>
	<dd>
	
Name | Definitions
-- | --
User | Individuals 				who use and 				interact with 				the application 				for various 				purposes.
Actor | Any 				entity, 				including 				users 				or 				other 				software 				 				systems, 				that 				interacts 				with the 				primary system.
Object 				Detection | A 				computer 				vision 				technique 				that 				enables 				systems 				 				to 				identify 				objects 				in 				digital 				images, 				videos, and 				visual inputs.
Computer 				Vision | A subfield of Artificial 				Intelligence focused on 				making 				systems 				see 				and 				recognize objects 				using visual 				inputs.
YOLO 				Models | YOLO 				Models 				are 				a 				type 				of 				object 				detection 				algorithm 				used 				in 				computer 				vision.
Javascript | A 				scripting language commonly used to enhance 				the 				interactivity 				and 				functionality of 				web pages.
SvelteJS | A 				JavaScript 				framework used 				to 				build 				user 				 				interfaces.
Kotlin | A 				programming 				language 				often 				used 				for 				developing Android 				applications.
Python | A 				versatile programming language widely used for 				various applications.
Database | Organized 				collection of 				structured 				data, storing user 				settings, camera 				configurations, and 				statistical data 				for 				local processing 				in Insightio.
System 				Server | Component 				managing licenses 				in the 				current 				 				Insightio 				design, with potential future integration for 				enhanced license 				control and 				cloud-based 				solutions.
IP | Internet protocol
Id | Unique Identifier
UI | Interface between the user and the application

</dl>
</body>
</html>
 
## 2. System Overview

The system is designed as a comprehensive platform offering users crowd and object counting capabilities, providing valuable statistical insights to businesses. Operating under the brand name "Insightio," the platform is accessible through a user-friendly web interface and offers simplicity from account creation to data analysis with the business-specific account.

Users engage with Insightio by creating accounts, a straightforward process involving the provision of basic details such as email addresses, usernames, and secure passwords. Users must extend their accounts by procuring licenses during the registration process, each associated with a unique license key.

The core functionality of Insightio revolves around real-time counting and tracking. Upon successful account creation and license procurement, users can configure cameras, define tracking settings, and initiate the counting process. The platform seamlessly communicates with cameras, retrieves data, and employs advanced AI algorithms for object recognition and tracking.

Users have the flexibility to configure cameras, provide device URLs, choose target classes, and define capture zones for concentrated counting efforts. The server manages the distribution of camera settings to the counting software, ensuring accurate and reliable recording based on user-configured parameters.

In summary, Insightio is a versatile platform that caters to the needs of businesses seeking to leverage crowd and object counting for informed decision-making. With its user- centric design, robust functionality, and emphasis on real-time data analysis, Insightio stands as a valuable tool for businesses across various industries.

## 3. System Design

Insightio's system architecture is designed to support desktop applications, with the
main purpose of providing businesses object counting and tracking solutions. Along with its
3 layered architecture, this design choice allows the application to be deployed locally on
clients, offering centralized enhanced control, reduced dependency and direct management of
data processing.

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

### 4.1. INS-UC-001: Dashboard Integration

#### 4.1.1. INS-UC-001 Sequence Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/120946670/f4af8f4c-ad16-4d89-880f-1cb34746113d">
</p>

#### 4.1.2. INS-UC-001 Activity Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/120946670/7747eb17-6753-415d-ae7c-048629bfb8f2">
</p>

### 4.2. INS-UC-002: Client-Server Communication

#### 4.2.1. INS-UC-002 Sequence Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/0226f1c4-56df-4365-bbfb-a0b15189429c">


#### 4.2.2. INS-UC-002 Activity Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/f34e0d63-1c33-4c9e-b933-d61efb47bdb0">


### 4.3. INS-UC-003: AI-Driven Object Tracking

#### 4.3.1. INS-UC-003 Sequence Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/bc35deeb-1653-4e8c-b146-a7badd5569f6">

#### 4.3.2. INS-UC-003 Activity Diagram
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/fb2d09ee-c972-4de3-923e-1ff5e70ca524">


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

