| Version | Date       | Author        | Comments                          |
| ------- | ---------- | --------      | --------------------------------- |
| 1.0.0   | 2023-28-10 | Aziz Carducci | Started Document, added layout    |
| 1.1.0   | 2023-29-10 | Aziz Carducci | Introduced Use Cases              |
| 1.2.0   | 2023-01-11 | Aziz Carducci | Added requirments                 |
| 1.2.1   | 2023-01-11 | Aziz Carducci | fixed requirements after meeting  |
| 1.3.0   | 2023-04-11 | Aziz Carducci | Fixed Layout, added requirements  |

## Purpose
The purpose of this Software Requirements Specification (SRS) is to provide a detailed description of the requirements for the development of a web-based ECAD Topology Editor, written in java-script with the Framework Angular, integrated with the existing AAS Viewer. The system aims to facilitate the assembly and manipulation of electrical wiring topologies derived from AAS models.

## Scope
This SRS outlines the key features and functionality of the proposed system, including the integration of Angular and SVG graphics creation, AAS server setup, and usability concepts. The system also includes documentation and will be hosted on Github.

## Use Cases

| Use Case ID | Use Case Name                                | Use Case Objective                                   | Conditions to Trigger | System Involved      | Success Bound        | Post-conditions                          | Users           |
|-------------|---------------------------------------------|-----------------------------------------------------|------------------------|----------------------|----------------------|----------------------------------------|-----------------|
| UC-001      | Assembling Electrical Wiring Topologies    | Enable users to design complex electrical topologies | User interacts with AAS viewer and Topology Editor | Topology Editor, AAS Viewer | Electrical topology is successfully designed | Created electrical topology is saved and can be edited further | Engineers, Designers |
| UC-002      | Drag & Drop Mechanism                       | Simplify AAS modeling by enabling Drag & Drop         | User interacts with AAS viewer and Topology Editor | Topology Editor, AAS Viewer | Successful Drag & Drop operation | AAS model is modified with added elements | Engineers, Designers |
| UC-003      | Creating Electrical Topologies              | Allow users to combine nodes and edges into topologies | User interacts with Topology Editor | Topology Editor | Electrical topology is successfully created | Created electrical topology is saved and can be edited further | Engineers, Designers |
| UC-004      | Topology Loading and Saving                 | Enable users to load and save topologies             | User interacts with Topology Editor | Topology Editor | Successful loading and saving of topologies | Loaded and saved topologies maintain data integrity | Engineers, Designers |


## Functional Requirments

### /REQ1/: AAS Server Setup

**Description:** The system should facilitate the setup of an Asset Administration Shell (AAS) server with basic models, including devices and connections with ECAD submodel information.

| Input                        | Processing                                  | Output                     |
|------------------------------|--------------------------------------------|----------------------------|
| AAS server configuration     | Server setup automation process             | Functional AAS server setup |

**Acceptance Criteria:** The requirement is met when the AAS server is set up successfully with the required basic models and ECAD submodel information.

---
Implementation of a topology editor inside the aas viewer
### /REQ2/: Implementation of a Topology Editor inside the AAS Viewer

**Description:** Enhance the AAS viewer by implementing it with a Topology Editor to provide a seamless user experience and improved functionality.

| Input                          | Processing                                       | Output                        |
|--------------------------------|-------------------------------------------------|-------------------------------|
| Integration of AAS Viewer and Topology Editor | Development of integration features | AAS Viewer and Topology Editor work seamlessly together |
| User interactions with the integrated system |                                             | Improved functionality and usability |

**Acceptance Criteria:** The enhancement is met when the AAS viewer is successfully implemented with the Topology Editor, and users can utilize the combine functionality to improve their workflow.

---

### /REQ3/: Drag and Drop Mechanism

**Description:** Implement a Drag & Drop mechanism between the AAS viewer and the Topology Editor to simplify AAS modeling.

| Input                       | Processing                                       | Output                       |
|-----------------------------|-------------------------------------------------|------------------------------|
|AAS viewer and Topology Editor| Development of Drag & Drop functionality        | Successful Drag & Drop operation |
                                             

**Acceptance Criteria:** The requirement is met when users can efficiently use the Drag & Drop mechanism to add elements from the AAS viewer to the Topology Editor.

---
Assembling Electrical Wiring Topologies from AAS Models
### /REQ4/: Node to Edge Connection with Electrical wiring

**Description:** The system should enable users to connect nodes and edges between the different AAS models

| Input                 | Processing                           | Output                  |
|-----------------------|--------------------------------------|-------------------------|
| Node to Edge Connection| Development of connection functionality | Successful node to edge connection |
                                      
**Acceptance Criteria:** The requirement is met when users can successfully connect nodes and edges, and the connection is established without errors.

---

### /REQ5/: Compatibility Check between Nodes and Edges

**Description:** The system should perform an implicit compatibility check to ensure that the connection points on nodes are compatible with the connectors on edges to avoid configuration errors.

| Input                      | Processing                                | Output                       |
|----------------------------|-------------------------------------------|------------------------------|
| Node to Edge connection    | //Check with the developer team   | Compatibility validation     |

**Acceptance Criteria:** The requirement is met when the compatibility check process validates the connection points correctly.

---

### /REQ6/: SVG Graphics Creation

**Description:** The system must allow users to create SVG graphics with connection modeling.

| Input                 | Processing                           | Output                  |
|-----------------------|--------------------------------------|-------------------------|
|  AAS Modeling with connections| //check with developer Team          | Created SVG graphics|

**Acceptance Criteria:** The requirement is met when users can successfully create SVG graphics with connection modeling within the system.

---

## Non-Functional Requirements

### /REQ7/: User Documentation

**Description:** Create structured online user documentation using mkDocs to guide users on system usage and configuration.

| Input             | Processing                           | Output              |
|-------------------|-------------------------------------|---------------------|
| User guide data   | Documentation creation and setup     | Online user manual |

**Acceptance Criteria:** The requirement is met when the online user documentation is complete and accessible, providing effective guidance to users.

---

### /REQ8/: User-Friendly Interface

**Description:** The web-based editor should have an intuitive and user-friendly interface that allows users to easily manipulate and arrange nodes and edges.

| Input               | Processing                                   | Output                       |
|---------------------|---------------------------------------------|------------------------------|
| User interactions   | User interface design and development       | User-friendly interface      |

**Acceptance Criteria:** The requirement is met when users can efficiently manipulate and arrange nodes and edges through the interface.

---

### /REQ9/: Compatibility and Browser Support

**Description:** The web-based editor should be compatible with a range of web browsers to ensure accessibility for a broad user base.

| Input                | Processing                 | Output                     |
|----------------------|---------------------------|----------------------------|
| Web browser types    | Compatibility testing     | Compatibility with browsers |

**Acceptance Criteria:** The requirement is met when the web-based editor functions correctly and is accessible across a range of supported web browsers.

---


