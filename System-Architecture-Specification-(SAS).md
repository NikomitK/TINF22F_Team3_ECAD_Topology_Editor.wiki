
| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 0.1   |  27.10.2023 | Nikolas Bodenmüller| Created Document, added structure, added initial content                      |
| 0.2   | 29.10.2023 | Nikolas Bodenmüller| Review of details          |
| 1.0   | 07.11.2023 | Nikolas Bodenmüller | Final polish    |
| 1.1   | 02.05.2024 | Nikolas Bodenmüller | Change availability description |

# Table of contents
1. [Introduction](#1-introduction)
2. [System Overview](#2-system-overview)
3. [Software Environment](#3-return-on-investment)
4. [Quality Concept](#4-time-scope)
5. [Maintainability](#5-working-hours-per-work-package)
6. [Usability Concept](#6-expenses)
    - [6.1 Intuitiveness](#31-intuitiveness)
    - [6.2 Efficiency](#31-efficiency)
    - [6.3 Reliability](#31-reliability)
    - [6.4 Appearance](#31-appearance)
    - [6.5 Simplicity](#31-simplicity)
    - [6.6 Expressiveness](#31-expressiveness)
7. [Architectural Concept](#7-architectural-concept)
8. [System Design](#8-system-design)
9. [Technical Concepts](#9-technical-concepts)
    - [9.1 Data Model](#31-data-model)
    - [9.1 Persistence](#31-persistence)
    - [9.1 User Interface](#31-user-interface)
    - [9.1 Ergonomics](#31-ergonomics)
    - [9.1 Testability](#31-testability)
    - [9.1 Availability](#31-availability)

# Introduction
The goal of this project is to enhance a web-based application, which allows users to view AAS-Components, by adding the feature to create topologies with AAS-Components.

# System Overview
The system provides the user with a graphical user interface, that offers the possibility of sorting products and filtering them by properties. These products can be added to a topology with drag and drop.

# Software Environment
The frontend of the previous application relies on the React library, which uses the back-end JavaScript runtime environment Node.js. This existing code will be migrated into an application that utilizes the Angular framework. When the application is running, the user can access the GUI with any browser supporting the HTML 5 standard.
The backend of the application is a http server based on the bun JavaScript runtime, which can easily be accessed by a Rest API.

# Quality Concept
This part of the SAS explains and breaks down the problems that usually arise during the further development of software. This includes concepts for dealing with these problems and thus improving the quality of the final product.

# Maintainability
Because every system needs maintenance, a major focus of this project lies within dividing the system into maintainable modules. Dividing the software into smaller modules should help to make the software easier to analyze, maintain and modify.
To accomplish this, a component based frontend framework was chosen, to ensure the separation of independent functionalities.

# Usability Concept
The usability of the application is the main factor that determines whether users will consider it worth using. In order to assure usability, the following criteria are to be considered and maintained:

### Intuitiveness: 
The user should not require training or much experience with the application in order to understand and use it. Thus, the layout and features should be self-explanatory.

### Efficiency: 
The application should enable users to achieve high productivity when used. Therefore, the application should require low amount of steps to be taken in order for the user to reach a desired result.

### Reliability: 
The application should also have a low error rate, so users can trust it to produce the correct results consistently.

It is critical that these characteristics are incorporated within the application, however, they must be balanced and compromised between them have to be made, while the functionality of the application has to be maintained.
 
In order for the GUI to maintain these characteristics, the following guidelines are taken into consideration.

### Appearance: 
The GUI should feature a pleasant color palette, featuring a soft primary and matching secondary color. Additional colors are generally to be avoided, but may be used to signal special meaning, such as green for success and red for warnings.
Consistency: The GUI should use the same color palette across all of its elements and display elements objects in similar ways. Likewise, elements that look similar should behave similarly.

### Simplicity: 
The GUI should always contain a limited amount of elements at one time to allow the user to quickly recognize the displayed elements and their functionality. Different parts of the GUI should be accessible with few and non-convoluted steps.

### Expressiveness: 
Texts should generally be kept short and concise to convey meaning quickly. When possible, expressive icons should be used to convey meaning visually. Elements representing physical objects should contain images displaying that object. Special elements, such as input fields, should be marked in a special manner to easily distinguish them.

# Architectural Concept
The application is split into two layers, the presentation layer and the execution layer.

The presentation layer consists of the graphical user interface, which is tasked with handling user interaction. It displays information to the user using data received from the execution layer, and sends requested changes to it.

The execution layer contains most of the complex business logic. It receives requests from the presentation layer and responds to these with the requested data.

# System Design
The application is designed in a frontend-backend architecture. The frontend represents the presentation layer, while the backend represents the execution layer. They communicate via the Rest API, with the frontend sending HTTP requests and the backend returning matching HTTP responses.

![image](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor/assets/68833349/eb306013-3aa5-4aa4-bb9c-9ab6d45850f2)

The frontend consists of one module, the GUI. The GUI is an Angular based website, which can be accessed from the users web browser. It is tasked with displaying information to the user and taking their inputs. It is also responsible for providing a drag and drop mechanism to create topologies using the AAS-Components. 

The backend is a simple server, which handles the incoming HTTP requests by sending JSON responses of AAS Model Data to the frontend. 

# Technical Concepts

## Data Model
The predecessor project specified a JSON model for the communication between frontend and backend:
![image](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor/assets/68833349/930cf965-e3b3-428a-b48b-d9b257ce0dc8)
![image](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor/assets/68833349/0c15386c-8c2c-4147-8aa1-eb9a51514468)
![image](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor/assets/68833349/5c559a97-7d35-4a40-971b-4940edb6368b)

This model will be expanded on by including the specified connection types.

## Persistence
The application does not require storing data between sessions, but the user has the possibility to import/export their topologies from/to a JSON file.

## User Interface
The graphical user interface (GUI) is the interface between user and program logic. The user can use this GUI to list all parts on a server and sort them. The user can also get more detailed information about the parts and create topologies with them.

## Ergonomics
It is important for an ergonomic GUI to be intuitive, and the user experience as appealing as possible. This includes making sure that the GUI is visually appealing and that it is designed in such a way that the user intuitively understands how to use it.

## Testability
The software is composed of different modules. These modules are tested separately. The system test plan will provide more information, and the system test report will contain the results.

## Availability
The frontend application will be deployed in a GitHub pages environment, while the backend is only used for testing the frontend and will only be available as source code in the GitHub repository.