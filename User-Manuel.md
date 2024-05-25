## 1. Scope of Document
This manual serves as a comprehensive guide for effectively utilizing our software. From setup procedures to detailed explanations of each page's functionalities, users will find clear instructions for configuring cameras, setting up tracking parameters, and analyzing tracking data. With this resource, users can swiftly familiarize themselves with Insightio's capabilities, optimizing surveillance operations and leveraging valuable insights.

### 1.1 Release Dates

|     Date     |  Version |    Release Name     |
|--------------|----------|---------------------|
|  09.05.2024  |  v0.0.1  |  Pre-alpha Release  |
|  26.05.2024  |  v0.1.0  |  Alpha Release      |

### 1.2 Glossary

| Acronym | Definition                          |
|---------|-------------------------------------|
| API     | Application Programming Interface   |
| CPU     | Central Processing Unit             |
| GPU     | Graphics Processing Unit            |
| UI      | User Interface                      |
| IP      | Internet Protocol                   |
| VS Code | Visual Studio Code                  |
| URL     | Uniform Resource Locator            |
| CUDA    | Compute Unified Device Architecture |

## 2.Introduction

The Insightio platform provides crowd/object counting and tracking solutions for businesses.The use case of the system had been explained in the SRS document. The characteristics of the Insightio will be described in this document.

### 2.1 Requirements

#### 2.1.1 Hardware Requirements

Insightio operates optimally with hardware specifications such as an NVIDIA GPU supporting CUDA technology, coupled with at least 4GB of RAM for efficient data processing. Additionally, a multi-core CPU with a minimum of 2.0 GHz clock speed ensures smooth execution of computational tasks. By meeting these hardware requirements, users can expect seamless analysis of surveillance data and enhanced performance when utilizing Insightio for their monitoring needs.

#### 2.1.2 Software Requirements

Insightio is only compatible with Windows 10 and WIndows 11 operating systems. This choice is deliberate, as older operating systems are no longer supported by the software packages utilized alongside Insightio. 

## 3. Preparation for Installing the Application

* Kotlin and Electron Interpreters are required. IntelliJ IDEA for Kotlin and Visual Studio Code for Electron are recommended.
* MongoDB and Postman required for creating the initial user and configuring the camera settings through API interactions.
* Python 3.11 is required. Please refer to README.md in the InsightioTracker directory for installation instructions and additional resources.
* [Setting up CUDA](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/tree/main/InsightioTracker#setting-up-cuda-for-gpu-usage)

## 4. Getting Started
* [Download](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/releases/tag/v0.0.1) the Insightio at the GitHub page. The [zip file](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/archive/refs/tags/v0.0.1.zip) is the source code and base documents of Insightio.

* For setting up InsightioTracker and InsightioUI, it is recommended to use Visual Studio Code.

  ![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/blob/main/docs/assets/wiki-images/OpenVSCode.png)

* Follow the instructions in the [InsightioTracker's README.md](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/tree/main/InsightioTracker#build-instructions) to set up the virtual environment, install dependencies, and configure PyTorch.

* [Setting up UI](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/tree/main/InsightioUI/insightio-ui#project-setup)


* Open IntelliJ and run the server.

  ![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/blob/main/docs/assets/wiki-images/OpenIntelliJ.jpeg)

* Load Maven dependencies from IntelliJ.

  ![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/blob/main/docs/assets/wiki-images/MavenDependencies.jpeg)

* Run Server.

  ![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/blob/main/docs/assets/wiki-images/RunServer.jpeg)

* Add MongoDB Configuration.

  * Connect to localhost:27017 in MongoDB Compass.
  * Create a database called "user-insightio".
  * Create 3 separate folders called: "CameraSettings", "Users", and "user-insightio".
  * Create an object as given below without the ID.

![Mongo DB Camera Congiguration](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/4d3399e5-3e25-4411-9015-3545665be4dd)

* To enter your login information using Postman, proceed as follows:
  * Open Postman and navigate to the 'New Request' page.
  * Select 'POST' as the method and use the URL: http://localhost:8091/users.
  * In the 'Body' tab, select 'raw' and choose 'JSON' from the dropdown menu.
  * Input the login credentials as demonstrated. 

![Postman](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/9c8bb711-9cc3-4ec0-a61a-1a831c5dd086)

* To run UI, it is recommended to use VS Code. Execute the "yarn dev" command.

## 5. Using Insightio

Simple steps to help using the Insightio platform effectively.

### 5.1 Login
Enter your username and password, upon successful authentication, you will gain access to the application.

![Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/e823ab2e-91a4-4cc0-acb3-9252cba27c48)

### 5.2 Main Dashboard
The main page of the application serves as a central hub for various functionalities, including camera selection, target selection, and chart viewing.

![Dashboard](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/a3c54ef0-3222-49da-9906-5d54a5d7c61e)

### 5.3 Select Time Frame
You can utilize the drop-down menu to choose a time frame for the chart.

![Time Frame](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/04a11f84-252b-4bc9-8d89-78e1086a3c75)

### 5.4 Select Target
Select target objects to count.

![Select Target](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/624cedeb-3d82-4f78-b87f-d3e6035f9a05)

### 5.5 Account Page
Users can update their account information using this page.

![Account Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/92d2a6de-7595-4ddd-aeb4-8214ca9b366b)

### 5.6 Configure Camera settings
Within the camera configuration page, users have the capability to manage cameras, whether built-in or IP, and customize tracking parameters. This includes:
  * Adding or Editing Cameras
  * Target Selection for Counting
  * Drawing Zones for Targets

![Camera Settings](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/cf2078b3-ede7-4218-b273-b6b06116e13a)

![Camera Settings - IP](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/d6902ded-d43c-4acc-99f8-449e7528309f)

#### 5.6.1 Choose Targets
Users can designate specific targets they wish to count within camera feeds.

![Choose Targets](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/a21ea42a-5dbf-4508-9718-d49a8d4fac92)

#### 5.6.2 Choose Draw Zones
Users can define zones within camera feeds for target tracking purposes. These zones can be delineated as either lines or rectangles.

![Draw Zones](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/da137217-a919-4dbd-be70-1bb7d2f6d771)

#### 5.6.3 Add/Edit Camera
Users can add new cameras to the system or modify existing cameras whether they are built-in or IP cameras.

![Edit Camera](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/82474697-cab1-42cd-a490-9ab6bdbc7401)

### 5.10 Settings
Users can change the system theme as Light, Dark or System Default.

![Settings](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/ce3018ad-ed77-4f15-a651-e5986a3c47a5)

