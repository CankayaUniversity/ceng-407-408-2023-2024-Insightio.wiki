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
