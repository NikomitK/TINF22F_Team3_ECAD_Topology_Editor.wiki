| Version | Date       | Author        | Comments                          |
| ------- | ---------- | --------      | --------------------------------- |
| 1.0.0   | 12.04.2024 | Sven Sendke   | Started Document, added layout    |
| 1.1.0   | 12.04.2024 | Sven Sendke   | Added Introduction                |
| 1.2.0   | 12.04.2024 | Sven Sendke   | Added 1.1 to 1.3                  |
| 1.3.0   | 12.04.2024 | Sven Sendke   | Added 2 and 3                     |
| 1.4.0   | 19.04.2024 | Sven Sendke   | Added table 2                     |
| 1.5.0   | 19.04.2024 | Sven Sendke   | Added table 3                     |
| 2.0.0   | 19.04.2024 | Sven Sendke   | Added table 5                     |
| 3.0.0   | 01.05.2024 | Sven Sendke   | Added test suits                  |


# Table of contents

# 1. Introduction
This document specifies the testing approach and procedures for the software application [TINF22F_Team3_ECAD_Topology_Editor](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor). Its purpose is to verify the functionality and reliability of the project before its finalisation.

The tests described in this document are performed using manual testing methods. Based on this test plan, the System Test Report (STR) is produced, which contains all the results of the tests performed.

This test plan provides an overview of the system test, including the features to be tested, the test strategy and approach, the test equipment, and the various test suites and test cases.

## 1.1 Scope 
This STP will verify whether the mentioned software performs well on all the requirements and functionalities that have been described by the SRS (System Requirement Specification).

## 1.2 Definitions
**STP** System Test Plan\
**TS** Test Suite\
**TC** Test Case

## 1.3 Product names and attributes
The following test object will be examined:
| Ref.-Id | Product Number              | Product Name          | Product Description                                |
| ------- | --------------------------- | --------------------- | -------------------------------------------------- |
| 1       | Build v0.9 (commit cc2da04) | ECAD Topology Editor  | Web-based Topology Editor for AAS Model Assembly   |


# 2. Features
The following requirements must be verified through the testing process. The table below shows the mapping between the requirements from the SRS and the corresponding test suites or test cases.
| Requirement ID         | Functionality                                                | Priority | Test suite ID |
|------------------------|--------------------------------------------------------------|----------|---------------|
| REQ1: AAS Server Setup | Facilitate setup of AAS server with basic models, including devices and connections with ECAD submodel information. | A |            |
| REQ2: Implementation of a Topology Editor inside the AAS Viewer | Enhance AAS viewer with Topology Editor for seamless user experience and improved functionality. | A     |            |
| REQ3: Drag and Drop Mechanism | Implement Drag & Drop between AAS viewer and Topology Editor to simplify modeling. | B |            |
| REQ4: Node to Edge Connection with wires | Enable users to connect nodes and edges between different AAS models. | A |            |
| REQ5: Compatibility Check between Nodes and Edges | Perform implicit compatibility check to ensure correct connections. | A |            |
| REQ6: SVG Graphics Creation | Allow users to create SVG graphics with connection modeling.  | B |            |

# 3. Overall strategy and approach
## 3.1 Testing strategy
The test cases are based on the requirements specified in the SRS. More information about these can be found in Chapter 2: Features. Each requirement shall be covered by at least one test case. Where appropriate, equivalence classes will be used to improve the efficiency and coverage of the tests performed. The limits of possible inputs are also tested.

## 3.2 System testing entrance criteria
To begin system testing, the software must be signed off as complete by the development team.

# 3.3 Test Preparation
Before initiating the testing process, the following steps must be completed:

1) Environment Setup:
Ensure that the software application [TINF22F_Team3_ECAD_Topology_Editor](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor) is deployed in a suitable test environment that mimics the production environment as closely as possible.

2) Test Data Preparation:
Populate the servers with the relevant JSON test data, including different asset types, manufacturers and sub-models to simulate realistic usage scenarios.
Prepare specific test data sets to cover all identified test cases, including assets with different characteristics (names, manufacturers, year of creation).

# 3.4 Testing Types
## 3.4.1 Usability Testing
User interface, cosmetic presentation and content are tested for accuracy and overall usability. The aim of usability testing is to ensure consistent and appropriate access and navigation to the different functionalities of the application.

## 3.4.2 Functional Testing
The aim of functional testing is to ensure that all the requirements and functionality specified in the SRS work as expected. This refers to functional requirements, business objectives or conditions, and other requirements that have come into scope during the course of the project (such as issue resolutions, change requests or feedback).

# 3.5 Suspension Criteria and Resumption Requirements
This section specifies the criteria for suspending all or part of the test activities for the items associated with this test plan.

## 3.5.1 Suspension Criteria
Testing will be suspended if an incident is found that does not allow the application to be tested further. If testing is suspended and changes are made to the front-end or back-end, they will be suspended until the test manager decides that the conditions for resuming testing have been met.

## 3.5.2 Resumption Requirements
Testing can be resumed when the functionality that caused the suspension has been fixed and successfully retested. In this case, the entire system test plan will be re-executed to ensure that the fix has not caused any other problems.

# 4. Test Equipment
The requirements for testing are
* A computer with a browser that supports HTML5 standards
* A working internet connection

# 5. Test data
We will use ten selected JSON files, where each file contains a model.

# 6 Test specifications
## 6.1 Naming conventions
Testcases and test suites will be named after the following structure:

Test suite = TS- TSFUNC\
Test case = TC- TSFUNC - TCFUNC - SEQNR\
TSFUNC = Abbreviation for the related test suite\
TCFUNC = Abbreviation for the related requirement\
SEQNR = sequential numbering of testcase within test suite (001)

## 6.2 Test suite \<TS-SERVER>
### 6.2.1 Test case \<TC-SERVER-SETUP-001>

| Testcase    |                                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------------------- |
| ID:         | TC-SERVER-SETUP-001                                                                                                |
| Name:       |                                                                                                                    |
| Req.-ID:    | REQ1                                                                                                               |
| Description | Verify the setup of AAS server with basic models, including devices and connections with ECAD submodel information |

| Teststeps    |                             |                             |
| ------------ | --------------------------- | --------------------------- |
| Step         | Action                      | Expected Result             |
| 1            |                             |                             |
| 2            |                             |                             |

## 6.3 Test suite \<TS-TOPOLOGYEDITOR>
### 6.3.1 Test case \<TC-TOPOLOGYEDITOR-INTEGRATION-001>

| Testcase    |               |
| ----------- | --------------------------- |
| ID:         | TC-TOPOLOGYEDITOR-INTEGRATION-001 |
| Name:       |  |
| Req.-ID:    | REQ2, REQ3 |
| Description |  |

| Teststeps    |                             |                             |
| ------------ | --------------------------- | --------------------------- |
| Step         | Action                      | Expected Result             |
| 1            |                             |                             |
| 2            |                             |                             |

### 6.3.2 Test case \<TC-TOPOLOGYEDITOR-JSON-002>

| Testcase    |               |
| ----------- | --------------------------- |
| ID:         | TC-TOPOLOGYEDITOR-JSON-002  |
| Name:       |                             |
| Req.-ID:    | REQ6                        |
| Description |                             |

| Teststeps    |                             |                             |
| ------------ | --------------------------- | --------------------------- |
| Step         | Action                      | Expected Result             |
| 1            |                             |                             |
| 2            |                             |                             |

## 6.4 Test suite \<TS-INTERFACE>
### 6.4.1 Test case \<TC-INTERFACE-UIFUNCTIONALITY-002>

| Testcase    |                                  |
| ----------- | -------------------------------- |
| ID:         | TC-INTERFACE-UIFUNCTIONALITY-002 |
| Name:       |                                  |
| Req.-ID:    | REQ3, REQ4                       |
| Description |                                  |

| Teststeps    |                             |                             |
| ------------ | --------------------------- | --------------------------- |
| Step         | Action                      | Expected Result             |
| 1            |                             |                             |
| 2            |                             |                             |

### 6.4.1 Test case \<TC-INTERFACE-ASSETMANAGEMENT-002>

| Testcase    |                                  |
| ----------- | -------------------------------- |
| ID:         | TC-INTERFACE-ASSETMANAGEMENT-001 |
| Name:       |                                  |
| Req.-ID:    | REQ4, REQ5                       |
| Description |                                  |

| Teststeps    |                             |                             |
| ------------ | --------------------------- | --------------------------- |
| Step         | Action                      | Expected Result             |
| 1            |                             |                             |
| 2            |                             |                             |


# TS-REQ1-AAS-Server-Setup
## Test Case: TC-REQ1-AAS-Server-Setup-001
- Description: Verify the setup of AAS server with basic models, including devices and connections with ECAD submodel information.
- Test Steps:
  1. Access the AAS server setup interface.
  2. Add a basic model with devices and connections.
- Expected Result: Models, devices, and connections are set up successfully.

# TS-REQ2-Topology-Editor-in-AAS-Viewer
## Test Case: TC-REQ2-Topology-Editor-in-AAS-Viewer-001
- Description: Validate the integration of Topology Editor into AAS viewer for enhanced user experience.
- Test Steps:
  1. Open AAS viewer and navigate to Topology Editor.
  2. Perform basic operations within the integrated Topology Editor.
- Expected Result: Topology Editor functions seamlessly within AAS viewer.

# TS-REQ3-Drag-and-Drop-Mechanism
## Test Case: TC-REQ3-Drag-and-Drop-Mechanism-001
- Description: Ensure Drag & Drop functionality between AAS viewer and Topology Editor.
- Test Steps:
  1. Drag an item from AAS viewer to Topology Editor.
  2. Verify the dropped item appears correctly.
- Expected Result: Successful Drag & Drop functionality.

# TS-REQ4-Node-to-Edge-Connection
## Test Case: TC-REQ4-Node-to-Edge-Connection-001
- Description: Test the ability to connect nodes and edges between different AAS models.
- Test Steps:
  1. Select nodes and establish connections with edges.
  2. Confirm connections are valid.
- Expected Result: Nodes and edges are connected as expected.

# TS-REQ5-Compatibility-Check
## Test Case: TC-REQ5-Compatibility-Check-001
- Description: Validate implicit compatibility check between nodes and edges.
- Test Steps:
  1. Attempt incompatible connections.
  2. Check for error messages or warnings.
- Expected Result: Incompatible connections are identified and prevented.

# TS-REQ6-SVG-Graphics-Creation
## Test Case: TC-REQ6-SVG-Graphics-Creation-001
- Description: Test the ability to create SVG graphics with connection modeling.
- Test Steps:
  1. Use the Topology Editor to generate SVG graphics.
  2. Verify SVG output.
- Expected Result: SVG graphics are created successfully.