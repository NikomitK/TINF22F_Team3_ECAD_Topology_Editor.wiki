# Welcome to the TINF22F_Team3_ECAD_Topology_Editor wiki!

| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 1.0.0   | 29.09.2023 | Sven Sendke| Initial release                     |
| 1.0.1   | 29.09.2023 | Sven Sendke| Corrected the library used          |
| 1.1.0   | 07.11.2023 | Aziz Carducci | Sorted and added Requirements    |
| 2.0.0   | 15.05.2023 | Aziz Carducci, Sven Sendke | Updated to fit new Requirements|

Live Demo at: https://nikomitk.github.io/TINF22F_Team3_ECAD_Topology_Editor/

**Further documentation can be found in our project at:**

**Presentation: '/PROJECT/Presentations/'**\
**Meeting protocols: '/PROJECT/MEETING_PROTOCOLS'**\
**Project schedule: '/PROJECT/TIME_SCHEDULE/'**

## About
In the course of a graded project in the lecture "Software engineering," we got the task to think about how to enhance the usability of an application that enables the assembly of electrical wiring topologies from AAS models. This involved developing a web-based Topology Editor using Angular, which would be integrated with an existing AAS-Viewer. The application allows users to combine nodes (devices with electrical connections) to create topologies. Users can conveniently extract Topologies from the AAS-Viewer. The User can move the models via drag-and-drop. Furthermore, the nodes and their associated connection points are realistically represented using SVG graphics, and the application implicitly performs compatibility checks between node connections to ensure accurate topologies.

## Requirements

### Functional

* Creation of SVG graphics with connection modeling.
* Setting up an AAS (Asset Administration Shell) server with basic models (i.e., some devices and connections with ECAD submodel information).
* Enhancement of the AAS viewer with the Topology Editor.
* Development of a Drag & Drop mechanism between the AAS viewer and the Topology Editor.
* Loading and saving topologies in the JSON file format with AAS referencing.
* Implementation and testing.

### Non-functional

* Hosting the functionality within the Github project.
* Identification of the main use cases and their associated usability concepts.
* Creation and linking of a structured online user documentation with Github Wiki.


## Design and Software development by
* Anders, Nico (Project Lead)
* Carducci, Aziz (Product Manager)
* Sendke, Sven (Test Management)
* Bodenmüller, Nikolas (System Architect)
* Kunath, Ralf (Documentation)
* Braun, Simon (Developer)
* Regemann, Alexander (Developer)
