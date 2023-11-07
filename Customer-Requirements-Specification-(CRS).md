| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 1.0.0   | 2023-29-09 | Nico Anders| Initial release                     |
| 1.0.1  | 2023-30-09| Nico Anders| Added Requirements and Use Cases     |
| 1.1.0   | 2023-13-10| Nico Anders, Simon Braun, Alexander Regemann| Updating the Use Cases and Requirements    |
| 1.1.1  | 2023-02-11| Nico Anders | Removed one Requirement     |
| 1.2.0  | 2023-03-11| Nico Anders | Added graphics     |
| 1.2.1  | 2023-04-11| Nico Anders | Final Additions |
| 1.3.0  | 2023-05-11| Nico Anders | Added Scope |
| 1.3.1  | 2023-05-11| Nico Anders | Small changes, fixed spelling mistake and formulations |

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

1. **Implicit Compatibility Check:**

   - The system should perform an implicit compatibility check to ensure that the connection points on nodes are compatible with the connectors on edges to  avoid configuration errors.

2. **User-Friendly Interface:**
   - The web-based editor should have an intuitive and user-friendly interface that allows users to easily manipulate and arrange nodes and edges.

3. **AAS Server Setup:**
   - The system should facilitate the setup of an Asset Administration Shell (AAS) server with basic models, including devices and connections with ECAD submodel information.

4. **SVG Graphics Creation:**
   - The system must allow users to create SVG graphics with connection modeling.

5. **Compatibility and Browser Support:**
   - The web-based editor should be compatible with a range of web browsers to ensure accessibility for a broad user base.

6. **User Documentation:**
   - Create structured online user documentation using mkDocs to guide users on system usage and configuration.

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