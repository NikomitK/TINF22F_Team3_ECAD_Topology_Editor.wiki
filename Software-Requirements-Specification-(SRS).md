| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 1.0.0   | 2023-28-10 | Aziz Carducci| Started Document, added layout    |
| 1.1.0   | 2023-29-10 | Aziz Carducci| Introduced Use Cases              |
| 1.2.0   | 2023-01-11 | Aziz Carducci| Added Requirments                 |


# Purpose
The purpose of this Software Requirements Specification (SRS) is to provide a detailed description of the requirements for the development of a web-based ECAD Topology Editor, written in java-script with the Framework Angular, integrated with the existing AAS Viewer. The system aims to facilitate the assembly and manipulation of electrical wiring topologies derived from AAS models.

# Scope
This SRS outlines the key features and functionality of the proposed system, including the integration of Angular and SVG graphics creation, AAS server setup, and usability concepts. The system also includes documentation and will be hosted on Github.

# Use Cases

| Use Case ID | Use Case Name                                | Use Case Objective                                   | Conditions to Trigger | System Involved      | Success Bound        | Post-conditions                          | Users           |
|-------------|---------------------------------------------|-----------------------------------------------------|------------------------|----------------------|----------------------|----------------------------------------|-----------------|
| UC-001      | Assembling Electrical Wiring Topologies    | Enable users to design complex electrical topologies | User interacts with AAS viewer and Topology Editor | Topology Editor, AAS Viewer | Electrical topology is successfully designed | Created electrical topology is saved and can be edited further | Engineers, Designers |
| UC-002      | Drag & Drop Mechanism                       | Simplify AAS modeling by enabling Drag & Drop         | User interacts with AAS viewer and Topology Editor | Topology Editor, AAS Viewer | Successful Drag & Drop operation | AAS model is modified with added elements | Engineers, Designers |
| UC-003      | Creating Electrical Topologies              | Allow users to combine nodes and edges into topologies | User interacts with Topology Editor | Topology Editor | Electrical topology is successfully created | Created electrical topology is saved and can be edited further | Engineers, Designers |
| UC-004      | Topology Loading and Saving                 | Enable users to load and save topologies             | User interacts with Topology Editor | Topology Editor | Successful loading and saving of topologies | Loaded and saved topologies maintain data integrity | Engineers, Designers |


//Space for image or model demonstrations if needed//

# Software Requirments

## /REQ1/: Compatibility Check between Nodes and Edges

**Description:** The system should perform an implicit compatibility check to ensure that the connection points on nodes are compatible with the connectors on edges to avoid configuration errors.

| Input                      | Processing                                | Output                       |
|----------------------------|-------------------------------------------|------------------------------|
| Node to Edge connection information| //Check with the developer team   | Compatibility validation     |

**Acceptance Criteria:** The requirement is met when the compatibility check process validates the connection points correctly.

---

## /REQ2/: Security Measures

**Description:** Ensure the security of user data, especially when extracting information from AAS models, to protect sensitive industrial information.

| Input                | Processing                       | Output                   |
|----------------------|---------------------------------|--------------------------|
| User and AAS model data | //Check with developer Team    | Safe data extraction   |

**Acceptance Criteria:** The requirement is met when user data is safely extracted from AAS models without compromising sensitive information.

---

## /REQ3/: AAS Server Setup

**Description:** The system should facilitate the setup of an Asset Administration Shell (AAS) server with basic models, including devices and connections with ECAD submodel information.

| Input                        | Processing                                  | Output                     |
|------------------------------|--------------------------------------------|----------------------------|
| AAS server configuration     | Server setup automation process             | Functional AAS server setup |

**Acceptance Criteria:** The requirement is met when the AAS server is set up successfully with the required basic models and ECAD submodel information.

---

## /REQ4/: SVG Graphics Creation

**Description:** The system must allow users to create SVG graphics with connection modeling.

| Input                 | Processing                            | Output                  |
|-----------------------|--------------------------------------|-------------------------|
| User actions          | //check with developer Team    | Created SVG graphics    |
| Connection modeling   |                                      |                         |

**Acceptance Criteria:** The requirement is met when users can successfully create SVG graphics with connection modeling within the system.

---

## /REQ5/: Compatibility and Browser Support

**Description:** The web-based editor should be compatible with a range of web browsers to ensure accessibility for a broad user base.

| Input                | Processing                 | Output                     |
|----------------------|---------------------------|----------------------------|
| Web browser types    | Compatibility testing     | Compatibility with browsers |

**Acceptance Criteria:** The requirement is met when the web-based editor functions correctly and is accessible across a range of supported web browsers.

---



