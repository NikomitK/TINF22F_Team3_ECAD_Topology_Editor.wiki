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
| 3.1.0   | 05.05.2024 | Sven Sendke   | Added table of contents           |
| 4.0.0   | 13.05.2024 | Sven Sendke   | Added first test case             |
| 4.1.0   | 13.05.2024 | Sven Sendke   | Added 4 test cases                |
| 4.1.0   | 14.05.2024 | Sven Sendke   | Added JSON test cases             |
| 4.3.0   | 15.05.2024 | Sven Sendke   | Added the last 4 test cases       |

# Table of contents
1. [Introduction](#1-introduction)
    - [1.1 Scope](#11-scope)
    - [1.2 Definitions](#12-definitions)
    - [1.3 Product names and attributes](#13-product-names-and-attributes)
2. [Features](#2-features)
3. [Overall Strategy and Approach](#3-overall-strategy-and-approach)
    - [3.1 Testing Strategy](#31-testing-strategy)
    - [3.2 System Testing Entrance Criteria](#32-system-testing-entrance-criteria)
    - [3.3 Test Preparation](#33-test-preparation)
    - [3.4 Testing Types](#34-testing-types)
        - [3.4.1 Usability Testing](#341-usability-testing)
        - [3.4.2 Functional Testing](#342-functional-testing)
    - [3.5 Suspension Criteria and Resumption Requirements](#35-suspension-criteria-and-resumption-requirements)
        - [3.5.1 Suspension Criteria](#351-suspension-criteria)
        - [3.5.2 Resumption Requirements](#352-resumption-requirements)
4. [Test Equipment](#4-test-equipment)
5. [Test Data](#5-test-data)
6. [Test Specifications](#6-test-specifications)
    - [6.1 Naming Conventions](#61-naming-conventions)
    - [6.2 Test Suite \<TS-SERVER>](#62-test-suite-ts-server)
        - [6.2.1 Test Case \<TC-SERVER-SETUP-001>](#621-test-case-tc-server-setup-001)
    - [6.3 Test Suite \<TS-TOPOLOGYEDITOR>](#63-test-suite-ts-topologyeditor)
        - [6.3.1 Test Case \<TC-TOPOLOGYEDITOR-INTEGRATION-001>](#631-test-case-tc-topologyeditor-integration-001)
        - [6.3.2 Test Case \<TC-TOPOLOGYEDITOR-JSON-002>](#632-test-case-tc-topologyeditor-json-002)
    - [6.4 Test Suite \<TS-INTERFACE>](#64-test-suite-ts-interface)
        - [6.4.1 Test Case \<TC-INTERFACE-FUNCTIONALITIES-001>](#641-test-case-tc-interface-functionalities-001)
        - [6.4.2 Test Case \<TC-INTERFACE-CONNECTIONS-002>](#642-test-case-tc-interface-connections-002)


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
| REQ1: AAS Server Setup | Facilitate setup of AAS server with basic models, including devices and connections with ECAD submodel information. | 4 |            |
| REQ2: Implementation of a Topology Editor inside the AAS Viewer | Enhance AAS viewer with Topology Editor for seamless user experience and improved functionality. | 5     |            |
| REQ3: Drag and Drop Mechanism | Implement Drag & Drop between AAS viewer and Topology Editor to simplify modeling. | 3 |            |
| REQ4: Node to Edge Connection with wires | Enable users to connect nodes and edges between different AAS models. | 3 |            |
| REQ5: Compatibility Check between Nodes and Edges | Perform implicit compatibility check to ensure correct connections. | 4 |            |
| REQ6: JSON Creation | Allow users to create JSONs with connection modeling.  | 2 |            |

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
* A Running Windows PC
* A computer with a browser that supports HTML5 standards
* A working internet connection
* Angular installed on the environments

# 5. Test data
We will use ten selected JSON files, where each file contains a model.

<table role="table">
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th colspan="1">Test data:</th>
<th colspan="2">TD-001</th>
</tr>
</thead>
<tbody>
<tr>
<th colspan="1">Dataset</th>
<th colspan="1">JSON</th>
<th colspan="1">Expected result</th>
</tr>
<tr>
<td colspan="1">01</td>
<td colspan="1">testjson.json</td>
<td colspan="1">PASS</td>
</tr>
<tr>
<td colspan="1">02</td>
<td colspan="1">58160.json</td>
<td colspan="1">PASS</td>
</tr>
<tr>
<td colspan="1">03</td>
<td colspan="1">testjson_f.json</td>
<td colspan="1">FAIL</td>
</tr>
</tbody>
</table>

# 6 Test specifications
## 6.1 Naming conventions
Testcases and test suites will be named after the following convention:

**TCT.FUNC.REQID.SQNR.TT**:\
– **TCT** = Testcase Type (TS = Test Suite, TC = Testcase\
– **FUNC** = Abbreviation for the related requirement functionality\
– **REQID** = sequential numbering of testcase, related to requirement numbering (123)\
– **SEQNR** = sequential numbering of testcase, not related to requirement numbering (001)\
– **TT** = Test type (C = Conformance, F = Functional, L = Load/Stress,
combined with A = Automated and/or S = Smoke/Regression)\
– **Short Description** with less than 50 characters\

## 6.2 Test suite \<TS-SERVER>
### 6.2.1 Test case \<TC-SERVER-SETUP-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-SERVER-SETUP-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Verify AAS Topology Editor </td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ1</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case checks if the AAS Topology Editor can be started.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Clone Repository with 'git clone https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor.git'</td>
<td>Github Repository should be cloned</td></tr><tr>
<td>2</td>
<td colspan="2">Use the cd command to move through the console to the 'SOURCE' directory within the repository.</td>
<td>In the console, navigate to the 'ecad-topologie-editor' directory of the repository using 'cd .\SOURCE\' and then 'cd .\ecad-topologie-editor\.'</td></tr><tr>
<td>3</td>
<td colspan="2">Run the following command in the console 'npm install'</td>
<td>Node packages should be installed</td></tr><tr>
<td>4</td>
<td colspan="2">Run the following command in the console 'ng serve'</td>
<td>The command local server should be launched</td></tr>
<td>5</td>
<td colspan="2">Go to the browser and open 'http://localhost:4200/'</td>
<td>localhost should be opened on port 4200</td></tr>
</tbody>
</table>

### 6.2.2 Test case \<TC-SERVER-SETUP-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-SERVER-SETUP-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Verify AAS Server Setup </td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ1</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies the setup of AAS server with basic models, including devices and connections with ECAD submodel information</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser.</td>
<td>The AAS Topology Editor should be loaded with the header and the input.</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the input 'Server' in the header.</td>
<td>The different server option should appear.</td></tr><tr>
<td>3</td>
<td colspan="2">Select the first server.</td>
<td>The different components should appear.</td></tr>
</tbody>
</table>

## 6.3 Test suite \<TS-TOPOLOGYEDITOR>
### 6.3.1 Test case \<TC-TOPOLOGYEDITOR-INTEGRATION-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-TOPOLOGYEDITOR-INTEGRATION-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Topology editor window</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ2, REQ3</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies the placement of the topology editor and if the items are displayed as they should.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser.</td>
<td>Topology Editor should appear on the right hand side of the screen.</td></tr><tr>
<td>2</td>
<td colspan="2">Press an item on the left.</td>
<td>The element should appear in the Topology Editor.</td></tr>
</tbody>
</table>

### 6.3.2 Test case \<TC-TOPOLOGYEDITOR-JSON-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-TOPOLOGYEDITOR-JSON-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Load and save JSON-file</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ6</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies the ability to save and load a connection model in JSON format</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the 'Load' button at the top right of the page.</td>
<td>A window to choose a JSON file should be displayed.</td></tr><tr>
<td>2</td>
<td colspan="2">Select a JSON file.</td>
<td>The topology editor should now display the various AAS components and connections.</td></tr><tr>
<td>3</td>
<td colspan="2">Change the topology by adding an AAS component.</td>
<td>The Topology should now look different from before.</td></tr><tr>
<td>4</td>
<td colspan="2">Press the "Save" button.</td>
<td>The JSON file should now exist locally.</td></tr><tr>
<td>5</td>
<td colspan="2">Reload the page.</td>
<td>No topology should be displayed.</td></tr><tr>
<td>6</td>
<td colspan="2">Load the new JSON file using the 'Load' button.</td>
<td>The newly downloaded topology should look the same as before.</td></tr>
</tbody>
</table>

### 6.3.3 Test case <TC-TOPOLOGYEDITOR-UI-003>
<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-TOPOLOGYEDITOR-UI-003&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Verify Topology Editor User Interface</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ2, REQ3, REQ4, REQ5</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies the user interface (UI) of the topology editor to ensure it meets usability and design requirements.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser.</td>
<td>The topology editor UI should load without errors.</td></tr><tr>
<td>2</td>
<td colspan="2">Navigate through the UI elements (Server input, search field, search button, download button).</td>
<td>All UI elements should be responsive and visually aligned to the design specifications..</td></tr><tr>
<td>3</td>
<td colspan="2">Perform basic interactions (drag & drop, cable connection).</td>
<td>The UI should respond smoothly and intuitively to user actions.</td></tr><tr>
<td>4</td>
<td colspan="2">Test UI behavior across different monitor resolutions.</td>
<td>The UI layout should adapt and remain functional on various monitor sizes.</td></tr>
</tbody>
</table>

## 6.4 Test suite \<TS-INTERFACE>
### 6.4.1 Test case \<TC-INTERFACE-FUNCTIONALITIES-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-INTERFACE-FUNCTIONALITIES-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Drag & drop and connections functionalities</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ3, REQ4</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies that the elements interact correctly, i.e. that the drag & drop and connections work correctly.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on a component on the left.</td>
<td>The AAS component should appear in the Topology Editor.</td></tr><tr>
<td>2</td>
<td colspan="2">Click on a AAS component on the left.</td>
<td>The AAS component should appear in the Topology Editor.</td></tr><tr>
<td>3</td>
<td colspan="2">Press on the component.</td>
<td>The cursor should change to a hand.</td></tr><tr>
<td>4</td>
<td colspan="2">Drag the component.</td>
<td>The component should follow the mouse pointer.</td></tr><tr>
<td>5</td>
<td colspan="2">Click on a second AAS component on the left.</td>
<td>Two AAS component should be in the Topology Editor.</td></tr><tr>
<td>6</td>
<td colspan="2">Press the buttons on both components.</td>
<td>The components should be connected by a cable.</td></tr>
</tbody>
</table>

### 6.4.2 Test case \<TC-INTERFACE-CONNECTIONS-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-INTERFACE-CONNECTIONS-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Connection of two cables.</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ4, REQ5</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies that it's not possible to connect two cables.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the editor button</td>
<td>The Topology Editor should open.</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the arrow buttons of two cable models</td>
<td>The two cable models should appear in the Topology Editor.</td></tr><tr>
<td>3</td>
<td colspan="2">Press on one button of each model</td>
<td>A message error should appear.</td></tr>
</tbody>
</table>

## 6.5 Test suite \<TS-LIMIT-VALUE-ANALYSIS>
### 6.5.1 Test case \<TC-LIMIT-VALUE-ANALYSIS-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-LIMIT-VALUE-ANALYSIS-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2"></td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">RE02, RE06</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies that Attempt to load a topology with missing elements.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the editor button</td>
<td>The Topology Editor should open.</td></tr><tr>
<td>2</td>
<td colspan="2">Create a topology.</td>
<td>The topology should</td></tr><tr>
<td>3</td>
<td colspan="2">Press on the save button</td>
<td>The topology should be saved locally.</td></tr><tr>
<td>4</td>
<td colspan="2">Delete lines in the JSON file</td>
<td>The JSON file should look different.</td></tr><tr>
<td>5</td>
<td colspan="2">Click on the load button</td>
<td>The file selection should appear.</td></tr><tr>
<td>6</td>
<td colspan="2">Load the created JSON</td>
<td>The System should throw an error.</td></tr>
</tbody>
</table>

### 6.5.2 Test case \<TC-LIMIT-VALUE-ANALYSIS-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-LIMIT-VALUE-ANALYSIS-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Many models on Topology Editor</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">RE02, RE03, RE04</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2"><p><em>This test case verifies that all available models fit on the topology editor without slowing down the program.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the editor button</td>
<td>The Topology Editor should open.</td></tr><tr>
<td>2</td>
<td colspan="2">CLick on every arrow of every model</td>
<td>All models should be displayed in the topology editor.</td></tr><tr>
<td>3</td>
<td colspan="2">Press on multiple connection buttons</td>
<td>The connections should be made without being slower than normaly.</td></tr><tr>
<td>3</td>
<td colspan="2">drag and drop multiple models.</td>
<td>The models should be dragged without slowing down the program.</td></tr><tr>
<td>4</td>
<td colspan="2">delete some models with the delete button.</td>
<td>The models should be deleted without slowing down the program.</td></tr>
</tbody>
</table>

### 6.5.3 Test case \<TC-LIMIT-VALUE-ANALYSIS-003>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-LIMIT-VALUE-ANALYSIS-003&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Wrong model</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ02</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2"><p><em>This test case verifies that you can't add wrong model.</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the editor button</td>
<td>The Topology Editor should open.</td></tr><tr>
<td>2</td>
<td colspan="2">Load the wrong JSON file using the 'Load' button.</td>
<td>The topology error should throw a error.</td></tr>
</tbody>
</table>