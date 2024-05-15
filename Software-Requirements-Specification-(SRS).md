| Version | Date       | Author        | Comments                           |
| ------- | ---------- | --------      | ---------------------------------- |
| 1.0.0   | 28.10.2023 | Aziz Carducci | Started Document, added layout     |
| 1.1.0   | 29.10.2023 | Aziz Carducci | Introduced Use Cases               |
| 1.2.0   | 01.11.2023 | Aziz Carducci | Added requirments                  |
| 1.2.1   | 01.11.2023 | Aziz Carducci | fixed requirements after meeting   |
| 1.3.0   | 04.11.2023 | Aziz Carducci | Fixed Layout, added requirements   |
| 1.4.0   | 19.04.2024 | Aziz Carducci | updated requirements after change  |
| 1.5.0   | 01.05.2024 | Aziz Carducci | Changed Requirement 6              |
| 1.6.0   | 15.05.2024 | Aziz Carducci | Finished "Processing"              |

## Purpose
The purpose of this Software Requirements Specification (SRS) is to provide a detailed description of the requirements for the development of a web-based ECAD Topology Editor, written in java-script with the Framework Angular, integrated with the existing AAS Viewer. The system aims to facilitate the assembly and manipulation of electrical wiring topologies derived from AAS models.

## Scope
This SRS outlines the key features and functionality of the proposed system, including the integration of Angular and SVG graphics creation, AAS server setup, and usability concepts. The system also includes documentation and will be hosted on Github.

## Use Cases

| Use Case ID | Use Case Name                                | Use Case Objective                                   | Conditions to Trigger | System Involved      | Success Bound        | Post-conditions                          | Users           |
|-------------|---------------------------------------------|-----------------------------------------------------|------------------------|----------------------|----------------------|----------------------------------------|-----------------|
| UC-001      | Assembling Electrical Wiring Topologies    | Enable users to design complex electrical topologies | User interacts with AAS viewer and Topology Editor | Topology Editor, AAS Viewer | Electrical topology is successfully designed | Created electrical topology is saved and can be edited further | Engineers, Designers |
| UC-002      | Drag & Drop Mechanism                       | Simplify AAS modeling by enabling Drag & Drop         | User interacts with AAS viewer and Topology Editor | Topology Editor, AAS Viewer | Successful Drag & Drop operation | AAS model is modified with added elements | Engineers, Designers |
| UC-003      | Connecting components with compatibility check​ | Allow users to combine nodes and edges into topologies and checks their compatibility| User interacts with Topology Editor | Topology Editor | Electrical topology is successfully created | Created electrical topology is saved and can be edited further | Engineers, Designers |
| UC-004      | Topology Loading and Saving                 | Enable users to load and save topologies             | User interacts with Topology Editor | Topology Editor | Successful loading and saving of topologies | Loaded and saved topologies maintain data integrity | Engineers, Designers |


## Functional Requirments

### /REQ1/: AAS Server Setup

**Description:** The system should facilitate the setup of an Asset Administration Shell (AAS) server with basic models, including devices and connections with ECAD submodel information.

| Input                        | Processing                                  | Output                     |
|------------------------------|--------------------------------------------|----------------------------|
| AAS server configuration     | Server setup automation process             | Functional AAS server setup |

**Acceptance Criteria:** The requirement is met when the AAS server is set up successfully with the required basic models and ECAD submodel information. When no ECAD submodel is avaible, at least one connection for a power supply and one connection for a data connection. Corresponding atrributes should be defined and filled manually.

---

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

### /REQ4/: Node to Node Connection with wires

**Description:** The system should enable users to connect nodes and edges between the different AAS models

| Input                 | Processing                           | Output                  |
|-----------------------|--------------------------------------|-------------------------|
| Node to Edge Connection| Development of connection functionality | Successful node to edge connection |
                                      
**Acceptance Criteria:** The requirement is met when users can successfully connect nodes and edges, and the connection is established without errors.

---

### /REQ5/: Compatibility Check between Nodes 

**Description:** The system shall perform an *abstract compatibility check* to ensure that the connection points on nodes are compatible with the connectors on edges to avoid configuration errors.

| Input                      | Processing                                | Output                       |
|----------------------------|-------------------------------------------|------------------------------|
| Node to Edge connection    | Development of Compatibility Check        | Compatibility validation     |

**Acceptance Criteria:** The requirement is met when the compatibility check process validates the connections on an *abstract level* correctly.

---

### /REQ6/: JSON Download

**Description:** The system must allow users to Download JSON files with connection modeling.

| Input                 | Processing                           | Output                  |
|-----------------------|--------------------------------------|-------------------------|
|  AAS Modeling with connections| Development of JSON Output          | Created JSON file|

**Acceptance Criteria:** The requirement is met when users can successfully Download JSON files with connection modeling within the system.

---

## Non-Functional Requirements

### /NF7/: User-Friendly Interface

**Description:** The web-based editor should have an intuitive and user-friendly interface that allows users to easily manipulate and arrange nodes and edges.

| Input               | Processing                                   | Output                       |
|---------------------|---------------------------------------------|------------------------------|
| User interactions   | User interface design and development       | User-friendly interface      |

**Acceptance Criteria:** The requirement is met when users can efficiently manipulate and arrange nodes and edges through the interface.

---

### /NF8/: Compatibility and Browser Support

**Description:** The web-based editor should be compatible with a range of web browsers to ensure accessibility for a broad user base.

| Input                | Processing                 | Output                     |
|----------------------|---------------------------|----------------------------|
| Web browser types    | Compatibility testing     | Compatibility with browsers |

**Acceptance Criteria:** The requirement is met when the web-based editor functions correctly and is accessible across a range of supported web browsers.

---


