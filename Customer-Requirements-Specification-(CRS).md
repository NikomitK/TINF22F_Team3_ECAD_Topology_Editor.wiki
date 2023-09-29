| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 1.0.0   | 2023-10-01 | John Doe | Initial release                        |
| 1.1.0   | 2023-10-15 | Jane Smith| Added new feature X                    |
| 1.1.1   | 2023-10-20 | Sam Brown | Fixed bug in feature Y                |
| 1.2.0   | 2023-11-05 | Mary Lee  | Improved user interface               |
| 1.2.1   | 2023-11-10 | Alex Chen | Fixed critical security issue         |
| 1.3.0   | 2023-12-01 | Emily Liu | Added support for plugin system        |

# Introduction

This Customer Requirement Specification (CRS) outlines the key requirements for the development of a system that encompasses various components including SVG graphics creation, AAS server setup, and integration with AntV Editor and Topology Editor. The system aims to provide a comprehensive solution for managing Asset Administration Shells (AAS) and associated usability concepts. The system will also include documentation and hosting on Github.

# Goal

The primary goal of this project is to develop a user-friendly web-based ECAD (Electrical Computer-Aided Design) Topology Editor, integrated with the existing AAS viewer, to enable engineers and designers to efficiently assemble and manipulate electrical wiring topologies derived from AAS models. This tool aims to streamline the process of creating comprehensive electrical topologies, enhancing productivity and accuracy in the field of electrical design and engineering.


# Use Cases

1. **SVG Graphics Creation:**
   - The system must allow users to create SVG graphics with connection modeling.

2. **AntV Editor Integration:**
   - Users should be able to utilize the generated SVGs in the AntV Editor seamlessly.

3. **AAS Server Setup:**
   - The system should facilitate the setup of an Asset Administration Shell (AAS) server with basic models, including devices and connections with ECAD submodel information.

4. **Topology Editor Enhancement:**
   - Enhance the AAS viewer with a Topology Editor to visualize and edit the relationships between AAS entities.

5. **Drag & Drop Mechanism:**
   - Implement a Drag & Drop mechanism between the AAS viewer and the Topology Editor to simplify AAS modeling.

6. **Topology Loading and Saving:**
   - Enable users to load and save topologies in the JSON file format, with AAS referencing to maintain data integrity.

7. **Implementation and Testing:**
   - Develop and thoroughly test all system components to ensure functionality and reliability.

8. **User Documentation:**
   - Create structured online user documentation using mkDocs to guide users on system usage and configuration.

9. **Github Hosting:**
   - Host the entire system and its components on Github for easy access and collaboration.

# Requirements

# Usability Concepts

* User-Friendly Interface: The system should have an intuitive user interface for ease of use.

* Efficiency: Users should be able to perform tasks efficiently and with minimal effort.

* Data Integrity: Ensure that data integrity is maintained when working with AAS and topologies.

* Scalability: The system should be scalable to accommodate future expansions and larger AAS models.

* Documentation: Comprehensive user documentation should be provided to guide users effectively.


# Acceptance Criteria

The system will be considered acceptable when:
* All functional and non-functional requirements are met.

* The system passes rigorous testing and quality assurance.

* The user documentation is complete and accessible.

* The system is hosted and available on Github.