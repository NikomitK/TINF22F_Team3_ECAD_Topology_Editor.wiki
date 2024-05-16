| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 1.0.0   | 29.09.2023| Nico Anders| Initial release                     |
| 1.0.1  | 30.09.2023| Nico Anders| Added Requirements and Use Cases     |
| 1.1.0   | 13.10.2023| Nico Anders, Simon Braun, Alexander Regemann| Updating the Use Cases and Requirements    |
| 1.1.1  | 02.11.2023| Nico Anders | Removed one Requirement     |
| 1.2.0  | 03.11.2023| Nico Anders | Added graphics     |
| 1.2.1  | 04.11.2023| Nico Anders | Final Additions |
| 1.3.0  | 05.11.2023| Nico Anders | Added Scope |
| 1.3.1  | 05.11.2023| Nico Anders | Small changes, fixed spelling mistake and formulations |
| 1.4.1  | 12.04.2024| Nico Anders | Added newly updated requirement |

1. [Version History](#version-history)
2. [Introduction](#introduction)
3. [Goal](#goal)
4. [In-Scope Components](#in-scope-components)
5. [Out-of-Scope Items](#out-of-scope-items)
6. [Use Cases](#use-cases)
7. [Requirements](#requirements)
    1. [Identification of Primary Use Cases and Usability Concepts](#identification-of-primary-use-cases-and-usability-concepts)
    2. [Generation of SVG Graphics with Connectivity Modeling](#generation-of-svg-graphics-with-connectivity-modeling)
    3. [Integration of SVGs into the AntV Editor](#integration-of-svgs-into-the-antv-editor)
    4. [Establishment of an AAS Server with Foundational Models](#establishment-of-an-aas-server-with-foundational-models)
    5. [Enhancement of the AAS Viewer with the Topology Editor](#enhancement-of-the-aas-viewer-with-the-topology-editor)
    6. [Development of a Drag & Drop Mechanism](#development-of-a-drag--drop-mechanism)
    7. [Loading and Saving of Topologies in JSON Format with AAS Referencing](#loading-and-saving-of-topologies-in-json-format-with-aas-referencing)
    8. [Implementation and Testing](#implementation-and-testing)
    9. [Creation of Structured Online User Documentation](#creation-of-structured-online-user-documentation)
    10. [GitHub Project Hosting](#github-project-hosting)
8. [Usability Concepts](#usability-concepts)
9. [Acceptance Criteria](#acceptance-criteria)

# Introduction

This Customer Requirement Specification (CRS) outlines the key requirements for the development of a system that encompasses various components including SVG graphics creation, AAS server setup, and integration with AntV Editor and Topology Editor. The system aims to provide a comprehensive solution for managing Asset Administration Shells (AAS) and associated usability concepts. The system will also include documentation and hosting on Github.

# Goal

The primary goal of this project is to develop a user-friendly web-based ECAD (Electrical Computer-Aided Design) Topology Editor, integrated with the existing AAS viewer, to enable engineers and designers to efficiently assemble and manipulate electrical wiring topologies derived from AAS models. This tool aims to streamline the process of creating comprehensive electrical topologies, enhancing productivity and accuracy in the field of electrical design and engineering.

# In-Scope Components

 **The following components and functionalities are within the project's scope:**
- SVG Graphics Creation: Users can create and edit SVG graphics with connection modeling through the system.
- AntV Editor Integration: Seamless integration with the AntV Editor, allowing users to work with generated SVGs within the editor.
- AAS Server Setup: The system provides the ability to set up an AAS server with basic models, including devices and connections, incorporating ECAD submodel information.
- Topology Editor Enhancement: Enhancing the AAS viewer with a Topology Editor to enable users to visualize and edit relationships between AAS entities.
- Connections and compability: Checking between node and edges
- Drag & Drop Mechanism: Implementation of a Drag & Drop mechanism between the AAS viewer and the Topology Editor to simplify AAS modeling.
- Topology Loading and Saving: Enabling users to load and save topologies in the JSON file format while maintaining AAS referencing for data integrity.
- Implementation and Testing: The development and thorough testing of all system components to ensure functionality and reliability.
- User Documentation: The creation of structured online user documentation using mkDocs to guide users on system usage and configuration.
- Github Hosting: Hosting the entire system and its components on Github for easy access and collaboration.

# Out-of-Scope Items
**The project scope does not encompass the following:**
- Development of features or functionalities not explicitly mentioned in the CRS.
- Integration with third-party systems or services that are not specified in the CRS.
- Detailed graphical design elements, which will be addressed as part of the development process but are not explicitly defined in the scope.

# Use Cases

1. **Assembling Electrical Wiring Topologies from AAS Models**
   - The user can efficiently design and generate complex electrical wiring configurations.

2. **Drag & Drop Mechanism:**
   - Implement a Drag & Drop mechanism between the AAS viewer and the Topology Editor to simplify AAS modeling.

3. **Creating Electrical Topologies by Combining Nodes and Edges**
   - The user should be able to combine nodes and edges into topologies.

4. **Topology Loading and Saving:**
   - Enable users to load and save topologies in the JSON file format, with AAS referencing to maintain data integrity.

# Requirements

1. **Identification of the primary use cases and their associated usability concepts:**
   - Conduct analysis to identify the key scenarios in which the system will be used and the corresponding aspects of usability to be addressed. This may involve user interviews, surveys, and analysis of similar systems.

2. **Generation of SVG graphics with connectivity modeling:**
   - Develop SVG (Scalable Vector Graphics) graphics that visually represent the system components and their connections. Ensure that the graphics accurately depict the relationships between elements within the system.

3. **Integration of SVGs into the AntV Editor:**
   - Implement functionality to seamlessly import SVG graphics into the AntV Editor, a web-based graph visualization tool. Ensure compatibility and smooth interaction between the SVGs and the editor's features.

4. **Establishment of an Asset Administration Shell (AAS) server with foundational models:**
   - Set up a server infrastructure to host the Asset Administration Shell (AAS), a digital representation of physical assets. Create basic models within the AAS server to represent system components and their attributes.

5. **Enhancement of the AAS Viewer with the Topology Editor:**
   - Extend the functionality of the AAS Viewer to include a Topology Editor, allowing users to visualize and manipulate the system's topology within the context of the AAS representation.

6. **Development of a Drag & Drop mechanism between the AAS Viewer and the Topology Editor:**
   - Implement a user-friendly Drag & Drop mechanism that enables seamless transfer of elements between the AAS Viewer and the Topology Editor. This feature should enhance user interaction and streamline topology editing.

7. **Loading and saving of topologies in JSON file format with AAS referencing:**
   - Develop functionality to load and save system topologies in JSON (JavaScript Object Notation) file format while ensuring proper referencing to AAS entities. This facilitates data exchange and interoperability with other systems.

8. **Implementation and testing:**
   - Code the required features based on the defined requirements and conduct thorough testing to verify functionality, performance, and reliability. Iteratively refine the implementation based on test results and user feedback.

9. **Creation of a structured online user documentation using GitHub:**
   - Compile comprehensive user documentation that provides clear instructions on how to use the system's features. Organize the documentation in a structured format and host it on GitHub for easy access and collaborative editing.

10. **Hosting of the functionality within the GitHub project:**
    - Ensure that all developed functionality, including code, documentation, and resources, is hosted within the GitHub project repository. This centralizes access to the project assets and facilitates collaboration among contributors.

When finished the Project should look like this

![grafik](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor/assets/123823524/5808a911-c387-40a1-82a6-050a6c245775)

# Usability Concepts

This section displays the already known non-functional requirements needed for the product.

* User-Friendly Interface: The system should have an intuitive user interface for ease of use.

* Efficiency: Users should be able to perform tasks efficiently and with minimal effort.

* Data Integrity: Ensure that data integrity is maintained when working with AAS and topologies.

* Scalability: The system should be scalable to accommodate future expansions and larger AAS models.

* Documentation: Comprehensive user documentation should be provided to guide users effectively.

* Browser: The webpage shall work in every Browser supporting the HTML 5 standard.

# Acceptance Criteria

The system will be considered acceptable when:
* All functional and non-functional requirements are met.

* The system passes rigorous testing and quality assurance.

* The user documentation is complete and accessible.

* The system is hosted and available on Github.