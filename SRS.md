## 1. Introduction                       

## 2. General Description

## 2.3. Overview of Functional Requirements

With solutions for crowd and object monitoring, Insightio is a strong platform that meets the counting and tracking needs of businesses. 
The technical backbone of the platform is composed of a server with that directly communicates with an object tracking software.

### 2.3.1. Designing User Interfaces:

* 	Account Creation: Simplified procedure for opening an account.
* 	License Procurement: Secure and efficient commercial license acquisition.       
* 	Camera Setup: Tracking zones and object classes are intuitively configured.
* 	Statistics Access: User-friendly presentation of statistical data through charts.

### 2.3.2. Overview of Functional Requirements:

* 	User authentication: Strong security to allow users to log in.
* 	Email Verification: Safely validate user accounts' emails.
* 	License management is the effective administration of business licenses.
* 	Camera Configuration: An easy-to-use configuration for both object tracking and cameras.
* 	Zone Definition: Creating polygonal zones for accurate tracking.
* 	Object Counting and Tracking: Reliable tracking is achieved with server-side scripts.
* 	Data processing: Optimized server-side operations to ensure effective data transfer.
* 	Object count statistics are visualized statistically using dynamic charts.
* 	User Password Reset: Safe methods for changing passwords.
* 	Error handling and logging: all-inclusive troubleshooting systems.



## 2.4. General Constraints and Assumptions

Insightio operates within a framework of constraints and assumptions that influence its functionality and user interactions. Understanding these factors is crucial for a comprehensive perspective on the platform's capabilities.
                                                                                                                            
### 2.4.1. Constraints

* 	Technology Compatibility: Supervision and YOLO models are integrated with Javascript, SvelteJS, Kotlin, and Python to form the foundation of Insightio. The compatibility of these technologies may impose limitations or restrictions that could affect the platform's functionality.

* 	Network Dependency: In order to ensure smooth data transfer between the server and frontend, the platform relies on a dependable network connection. The processing and visualization of data in real time may be impacted by any network connectivity issues or disruptions.

* 	User Compliance: It is anticipated that users will abide by license agreements and system guidelines. Access to specific features or services may be restricted in the event of non-compliance.

* 	Security Regulations: User authentication, data transmission, and system integrity all depend on adherence to security measures. Violating security protocols may compromise user data integrity and confidentiality.

### 2.4.2. Assumptions

* 	User Environment: It is anticipated that users will use common web browsers with JavaScript enabled to access Insightio. Any modifications to this assumed user environment could have an effect on the platform's usability and functionality.

* 	Email Reliability: Users' access to a dependable email service is assumed by the email verification process. Email delivery issues or delays might cause problems with the registration and verification procedures.

* 	Camera Functionality: Insightio makes the assumption that the platform's cameras are operational and able to take the desired pictures. Accurate object counting and tracking may be impacted by any hardware issues or camera capacity restrictions.

* 	Server Reliability: The platform counts on the client-side scripts that track and count objects to run consistently and dependably. Real-time tracking and data processing may be momentarily hampered by server outages or performance problems.

* 	Data Integrity: The accuracy and integrity of the data depends on the cameras being configured correctly and the object counting algorithms operating as meant. Inconsistencies in statistical visualization can result from deviations.

* 	Legal Compliance: It is expected of users to follow the laws governing the use of recording devices and the privacy of personal information. Legal violations and illegal use of the platform might be outside of Insightio's responsibility.
 
## 3. Specific Requirements

Insightio is a comprehensive platform designed to address the counting and tracking needs of businesses, offering solutions for both crowd and object monitoring. This section outlines the specific requirements that govern the functionality and user interface of the Insightio platform. The following subsections detail the interface requirements and provide a comprehensive description of the functional and non-functional requirements, each formulated to be precise, testable, and directly aligned with the project's objectives.

### 3.1. Interface Requirements

The interface of Insightio is designed to provide an intuitive and user-friendly experience for businesses seeking crowd and object counting solutions. The specifications for the user interface, such as account setup, camera configuration, and statistical data access, are described in this section.

#### 3.1.1. Account Creation

•	The system shall provide a user registration page with fields for username, email, and password.
•	System must allow passwords to be at least 8 characters long and to include at least one uppercase, one lowercase, one special character and one number.
•	Upon successful registration, the system shall send a confirmation email to the provided email address for account verification.
•	The user interface shall include a login page with fields for username and password.
•	Users shall have the option to reset their password via a 'Forgot Password' link on the login page.

#### 3.1.2. License Procurement

•	After successful login, users shall be able to access a section for procuring a commercial license.
•	The license procurement process shall guide users through selecting the appropriate licensing options and making the necessary payments securely.

#### 3.1.3. Camera Setup

•	The system shall provide a dashboard for users to add and configure cameras.
•	Users shall be able to specify the class of objects they intend to track for each camera.
•	Optionally, users may define polygonal zones on camera images to restrict counting to specific areas.

#### 3.1.4. Statistics Access

•	Upon successful camera configuration, users shall have access to statistical information related to the tracked subject such as average population, rush and non-peek hours.
•	The platform shall offer an intuitive interface for users to view and interact with the generated charts and plots.

### 3.2. Detailed Description of Functional Requirements

The particular functional requirements that specify how the Insightio platform behaves are described in this section. Each functional requirement listed here is designed with the ideas of precision and testability in mind.

#### 3.2.1. User Authentication

•	The system shall authenticate users based on their provided username and password.
•	System must log every login attempt for observability and reliability.
•	Failed login attempts shall trigger appropriate error messages for incorrect credentials.
•	Successful authentication shall grant users access to their personalized dashboard.

#### 3.2.2. Email Verification

•	Upon successful registration, the system shall send a verification email to the provided address.
•	Users must confirm their registration by clicking the verification link within the email.

#### 3.2.3. License Management

•	Users shall be able to select and purchase a suitable commercial license from the available options.
•	The system shall generate and associate a unique license key with each purchased license.

#### 3.2.4. Camera Configuration

•	Users shall be able to add new cameras to their account, providing necessary details such as camera name and IP address.
•	For each camera, users shall be able to specify the class of objects they wish to track.

#### 3.2.5. Zone Definition

•	Optionally, users may define polygonal zones on camera images to restrict counting to particular areas of interest.
•	The system shall provide an intuitive interface for users to draw and modify these zones.

#### 3.2.6. Object Counting and Tracking

•	Once cameras are configured, a server-side script shall execute to perform object counting and tracking.
•	The script shall run concurrently for each active camera, relaying gathered information to the server.

#### 3.2.7. Data Processing

•	The server shall process the received data from active cameras for transmission to the platform's frontend.
•	Data processing shall include aggregation and formatting of object count information.

#### 3.2.8. Statistical Visualization

•	The platform shall generate charts and plots based on the received object count data.
•	Users shall have the ability to select specific time periods (day, week, month, year, etc.) for visualization.

#### 3.2.9. User Password Reset

•	The system shall allow users to reset their password by providing their registered email address.
•	A password reset link shall be sent to the user's email for security verification.

#### 3.2.10. Error Handling and Logging

•	The platform shall implement robust error handling mechanisms to gracefully manage unexpected events.
•	Detailed logs shall be maintained to track system behavior and aid in debugging processes.

### 3.3. Detailed Description of Non-Functional Requirements

## 4. UML - Use Cases

Use cases in Insightio represent essential functionalities that cater to the diverse needs of its users. Each use case encapsulates a specific interaction scenario within the platform, contributing to its overall functionality.

### 4.1. INS-UC-001: Dashboard Integration

### 4.2. INS-UC-002: Server-Client Communication

### 4.3. INS-UC-003: AI-Driven Object Tracking
 
### 4.4. INS-UC-004: User Account Creation

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/8133af89-b259-4d40-855c-215f8c07e6e4">
</p>

Use Case Name: INS-UC-004

Related Use Cases: -

Actors: User, System Server

Description: The procedure through which a user creates an account on the Insightio platform is represented by this use case. It includes necessary actions like supplying an email address, generating a username, and establishing a strong password. Furthermore, users can extend this process by obtaining a license during account creation, for personal or enterprise use. A distinct license key produced by the system server is associated with the license procurement process.                                                                                      

Preconditions:

* 	The user has access to the Insightio website.
* 	The user has a stable internet connection.
* 	The user has not created an account on Insightio with the provided email address.

Postconditions:

* 	The user has successfully created an account on Insightio.
* 	If selected, the user has procured a license during the account creation process.
* 	If a license was procured, the system has associated a unique license key with the user’s account.

Main Flow for INS-UC-004:
 
1.	The user initiates the account creation process by visiting the Insightio website.
2.	The system prompts the user to enter their email address, desired username, and a secure password.
3.	Upon successful submission, the system verifies the provided information and creates a new user account.
4.	Optionally, the user may choose to extend the account creation process by selecting either an enterprise or personal license procurement.
5.	If the user selects a license, the system guides them through the license procurement process, associating a unique license key generated by the system server with the user's account.

Alternative Flow for INS-UC-004:

4.a. If there is an issue during the license procurement process (e.g., payment failure), the system provides appropriate error messages.

### 4.5. INS-UC-005: Camera Configuration

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/5558ac5f-e93a-4b23-bdc1-ff3056d9e366">
</p>

Use Case Name: INS-UC-005

Related Use Cases: -

Actors: User, System Server, Target Counter Software

Description: To initiate the recording of target counts, users must configure a camera through the platform interface. This setup involves assigning a name to the camera, specifying the URL of the camera device, and choosing target class(es) to inform the counting software about what to track. Optionally, at this stage, users can also estab-lish capture zones known as polygon zones, concentrating counting efforts on specif-ic regions within the camera feed. Users also have the option to choose or exclude statistical charts displaying the desired data from the captured camera feed. After completing the configuration, the camera settings are transmitted to the server for distribution to the counting software.

Preconditions:

•	User logged into the system.
•	User navigated to the camera configuration page.

Postconditions:

•	A new camera is accepted as a data source or a an existing camera is given new targets.
•	Alternatively, if provided device URL is invalid, camera configuration inser-tion or update fails.

 
Main Flow for INS-UC-005: 

1.	User specifies a camera name and provides the device URL.
2.	User chooses target class(es) for tracking.
3.	User optionally configures capture zones within the camera feed.
4.	User optionally customizes statistical charts for desired data display.
5.	User reviews and confirms the camera settings.
6.	User transmits the configured settings to the server.
7.	The server distributes the settings to the counting software.
8.	Server confirms validity of device URL.
9.	Counting software initiates recording based on the configured settings.

Alternative Flow for INS-UC-005:

 8.a.  If the server cannot confirm the provided device URL belongs to a valid camera device, server does not forward the settings to the tracking software and re-turns an error to the user interface which the interface then displays to the user.
 
## 5. DFDs Overview

The Data Flow Diagrams (DFDs) for Insightio offer a concise portrayal of the system's data interactions. At Level 0, key components of the ecosystem are highlighted. These entities form the foundational structure, showcasing the primary data flows between users, cameras, and the Insightio System. The DFDs collectively illustrate the initial data pathways and entities that shape the broader Insightio data ecosystem.

### 5.1. Level 0

In Level 0, the Data Flow Diagram (DFD) accentuates pivotal external factors and entities integral to the initial data exchanges. This delineation encapsulates the data transactions between the Insightio System and users, incorporating the camera devices they utilize. As illustrated in the diagram, Insightio assumes the role of an intermediary, managing and interpreting camera feeds to enhance user convenience.

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/3fc03e96-28ca-464a-a95a-bac6833a4e80">
</p>

### 5.2. Level 1

Transitioning to Level 1, a more comprehensive exploration unveils specific processes and data stores, offering a detailed insight into the operations performed by the Insightio System. The diagram categorizes these operations into four main components: User Login/Signup, encompassing processes related to user account management; Camera Configuration and Target Selection, involving procedures for establishing camera connections and specifying demographic data targets; Data Processing, representing all processes related to extracting target demographics from camera feed frames; and Demographics Visualizations, consolidating processes designed to present demographic data to users through charts and plots.

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/7bf38d29-89c6-4718-99e9-76f5c42d4e2f">
</p>

## 6. Conclusion
In summary, Insightio is a platform designed to meet businesses' crowd and object counting and tracking needs. This Software Requirements Specification (SRS) document provides an objective overview of the system's purpose, scope, and functional details.

The platform streamlines critical operations such user account creation, commercial license acquisition, camera setting, and statistical data access. It caters to a variety of user roles, including business owners, operations managers, security personnel, data analysts, general users, and technical support staff, with features tailored to their specific needs and technical competence.

The functional requirements emphasize clear and testable specifications and cover critical areas such as user authentication, license administration, camera setup, real-time tracking, and data processing. Security, performance, fault tolerance, maintainability, internationalization, server system capacity, connectivity, usability, documentation, and data accuracy are examples of non-functional requirements.

The use cases present practical situations exhibiting user interactions with the platform, hence assisting in a thorough knowledge of system functionality

In conclusion, Insightio is a comprehensive solution, and the requirements mentioned serve as a guide for the development process, ensuring the delivery of a secure, stable, and user-friendly platform. 
