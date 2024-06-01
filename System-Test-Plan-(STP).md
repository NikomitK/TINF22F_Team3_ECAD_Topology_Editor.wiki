| Version | Date       | Author        | Comments                                               |
| ------- | ---------- | --------      | ------------------------------------------------------ |
| 1.0.0   | 12.04.2024 | Sven Sendke   | Started Document, added layout                         |
| 1.1.0   | 12.04.2024 | Sven Sendke   | Added Introduction                                     |
| 1.2.0   | 12.04.2024 | Sven Sendke   | Added Scope, Definitions, Product names and attributes |
| 1.3.0   | 12.04.2024 | Sven Sendke   | Added Features, Overall Strategy and Approach          |
| 1.4.0   | 19.04.2024 | Sven Sendke   | Added test equipment                                   |
| 1.5.0   | 19.04.2024 | Sven Sendke   | Added table 3                                          |
| 2.0.0   | 19.04.2024 | Sven Sendke   | Added test data                                        |
| 3.0.0   | 01.05.2024 | Sven Sendke   | Added test suits                                       |
| 3.1.0   | 05.05.2024 | Sven Sendke   | Added table of contents                                |
| 4.0.0   | 13.05.2024 | Sven Sendke   | Added first test case                                  |
| 4.1.0   | 13.05.2024 | Sven Sendke   | Added 4 test cases                                     |
| 4.2.0   | 14.05.2024 | Sven Sendke   | Added JSON test cases                                  |
| 4.3.0   | 15.05.2024 | Sven Sendke   | Added the last 5 test cases                            |
| 5.0.0   | 01.06.2024 | Sven Sendke   | Fixed some errors                                      |

# Table of contents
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
        - [6.1.1 Test suite](#611-test-suite)
        - [6.1.2 Test case](#612-test-case)
    - [6.2 Test Suite \<TS-SERVER>](#62-test-suite-ts-server)
        - [6.2.1 Test Case \<TC-SERVER-SETUP-001>](#621-test-case-tc-server-setup-001)
        - [6.2.2 Test Case \<TC-SERVER-CONNECTION-002>](#622-test-case-tc-server-connection-002)
    - [6.3 Test Suite \<TS-TOPOLOGYEDITOR>](#63-test-suite-ts-topologyeditor)
        - [6.3.1 Test Case \<TC-TOPOLOGYEDITOR-INTEGRATION-001>](#631-test-case-tc-topologyeditor-integration-001)
        - [6.3.2 Test Case \<TC-TOPOLOGYEDITOR-JSON-002>](#632-test-case-tc-topologyeditor-json-002)
        - [6.3.3 Test Case \<TC-TOPOLOGYEDITOR-UI-003>](#633-test-case-tc-topologyeditor-ui-003)
    - [6.4 Test Suite \<TS-INTERFACE>](#64-test-suite-ts-interface)
        - [6.4.1 Test Case \<TC-INTERFACE-FUNCTIONALITIES-001>](#641-test-case-tc-interface-functionalities-001)
        - [6.4.2 Test Case \<TC-INTERFACE-CABLES-002>](#642-test-case-tc-interface-cables-002)
    - [6.5 Test Suite \<TS-VALIDATION>](#65-test-suite-ts-validation)
        - [6.5.1 Test Case \<TC-VALIDATION-JSON-001>](#651-test-case-tc-validation-json-001)
        - [6.5.2 Test Case \<TC-VALIDATION-CAPACITY-002>](#652-test-case-tc-validation-capacity-002)
        - [6.5.3 Test Case \<TC-VALIDATION-MODEL-003>](#653-test-case-tc-validation-model-003)

# 1. Introduction
This document specifies the testing approach and procedures for the software application [TINF22F_Team3_ECAD_Topology_Editor](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor). Its purpose is to verify the functionality and reliability of the project before its completion.

The tests described in this document are performed using manual testing methods. Based on this test plan, the System Test Report (STR) is produced, containing all the results of the tests performed.

This test plan provides an overview of the system test, including the features to be tested, the test strategy and approach, and the various test suites and test cases.

## 1.1 Scope 
This STP will verify whether the mentioned software performs well on all the requirements and functionalities that have been described by the SRS (System Requirement Specification).

## 1.2 Definitions
**STP** System Test Plan\
**TS** Test Suite\
**TC** Test Case\
**TD** Test Data

## 1.3 Product names and attributes
The following test object will be examined:
| Ref.-Id | Product Number              | Product Name          | Product Description                                |
| ------- | --------------------------- | --------------------- | -------------------------------------------------- |
| 1       | Build v0.9 (commit 70e32d7) | ECAD Topology Editor  | Web-based Topology Editor for AAS Model Assembly   |


# 2. Features
The following requirements must be verified through the testing process. The table below shows the mapping between the requirements from the SRS and the corresponding test suites or test cases.
| Requirement ID         | Functionality                                                | Priority | Test suite ID |
|------------------------|--------------------------------------------------------------|----------|---------------|
| REQ1: AAS Server Setup | Facilitate setup of AAS server with basic models, including devices and connections with ECAD submodel information. | 4 | TC-SERVER-SETUP-001, TC-SERVER-CONNECTION-002 |
| REQ2: Implementation of a Topology Editor inside the AAS Viewer | Enhance AAS viewer with Topology Editor for seamless user experience and improved functionality. | 5     | TC-TOPOLOGYEDITOR-INTEGRATION-001, TC-TOPOLOGYEDITOR-UI-003, TC-VALIDATION-JSON-001, TC-VALIDATION-CAPACITY-002, TC-VALIDATION-MODEL-003 |
| REQ3: Drag and Drop Mechanism | Implement Drag & Drop between AAS viewer and Topology Editor to simplify modeling. | 3 | TC-TOPOLOGYEDITOR-INTEGRATION-001, TC-TOPOLOGYEDITOR-UI-003, TC-INTERFACE-FUNCTIONALITIES-001, TC-VALIDATION-CAPACITY-002 |
| REQ4: Node to Node Connection with wires | Enable users to connect nodes between different AAS models. | 3 | TC-TOPOLOGYEDITOR-UI-003, TC-INTERFACE-FUNCTIONALITIES-001, TC-INTERFACE-CABLES-002, TC-VALIDATION-CAPACITY-002 |
| REQ5: Compatibility Check between Nodes | Perform implicit compatibility check to ensure correct connections. | 4 | TC-TOPOLOGYEDITOR-UI-003, TC-INTERFACE-CABLES-002 |
| REQ6: JSON Creation | Allow users to create JSONs with connection modeling.  | 2 | TC-TOPOLOGYEDITOR-JSON-002, TC-VALIDATION-JSON-001 |

# 3. Overall strategy and approach
## 3.1 Testing strategy
The test cases are based on the requirements specified in the SRS, and are each given a priority based on how much attention the requirement requires for testing. More information on these can be found in Chapter 2: [Features](#2-features). Each requirement is covered by at least one test case. Where appropriate, **equivalence class analysis** ([Äquivalenzklassenanalyse](https://de.wikipedia.org/wiki/Dynamisches_Software-Testverfahren#%C3%84quivalenzklassenbildung)) is used to improve the efficiency and coverage of the tests performed. The bounds of possible inputs are also tested with the **boundary value analysis** ([Grenzwertanalyse](https://de.wikipedia.org/wiki/Dynamisches_Software-Testverfahren#Grenzwertanalyse)).

## 3.2 System testing entrance criteria
To begin system testing, the software must be signed off as testable by the development team.

# 3.3 Test Preparation
Before initiating the testing process, the following steps must be completed:

1) **Environment Setup**:
Ensure that the software application [TINF22F_Team3_ECAD_Topology_Editor](https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor) is deployed in a suitable test environment that mimics the production environment as closely as possible.

2) **Test Data Preparation**:
Populate the environments with the relevant JSON test data, including different asset types, manufacturers and sub-models to simulate realistic usage scenarios.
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
Testing can be resumed when the functionality that caused the suspension has been fixed and successfully retested. In this case, the entire system test plan is re-executed to ensure that the fix has not caused any other problems.

# 4. Test Equipment
The requirements for testing are
* A running Windows PC
* A computer with a browser that supports HTML5 standards
* A working internet connection
* Angular CLI installed on the environment

# 5. Test data
We will use three selected JSON files, each containing an AAS model.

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
Test suites and test cases are named according to the following convention:

### 6.1.1 Test suite
**TS-TSNAME**:\
– **TSNAME** = The name of the test suite

### 6.1.2 Test case
**TC-TSNAME-TCNAME-SEQNR**:\
– **TSNAME** = The name of the test suite\
– **TCNAME** = The name of the test case\
– **SEQNR** = sequential numbering of test case (001)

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
<p><em>This test case verifies if the AAS topology editor can be started</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Clone Repository with 'git clone https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor.git'</td>
<td>Github repository should be cloned</td></tr><tr>
<td>2</td>
<td colspan="2">Use the cd command to move through the console to the 'SOURCE' directory within the repository using 'cd .\SOURCE\' and then 'cd .\ecad-topologie-editor\.</td>
<td>The console should be in the 'ecad-topology-editor' directory.</td></tr><tr>
<td>3</td>
<td colspan="2">Run the following command in the console 'npm install'</td>
<td>Node packages should be installed</td></tr><tr>
<td>4</td>
<td colspan="2">Run the following command in the console 'ng serve'</td>
<td>The local server should be launched</td></tr>
<td>5</td>
<td colspan="2">Go to the browser and open 'http://localhost:4200/'</td>
<td>localhost should be opened on port 4200</td></tr>
</tbody>
</table>

### 6.2.2 Test case \<TC-SERVER-CONNECTION-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-SERVER-CONNECTION-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Verify AAS Server Setup</td></tr><tr>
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
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The AAS topology editor should load</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the input 'Server' in the header</td>
<td>The different server option should appear</td></tr><tr>
<td>3</td>
<td colspan="2">Select the first server</td>
<td>The different AAS models should appear on the left side</td></tr>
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
<p><em>This test case verifies the placement of the topology editor and if the items are displayed as they should</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The AAS topology editor should load</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td></tr><tr>
<td>3</td>
<td colspan="2">Click the arrow on an AAS module</td>
<td>The module should appear in the topology editor</td></tr>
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
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The AAS topology editor should load</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td></tr><tr>
<td>3</td>
<td colspan="2">Click on the 'Load' button at the top right of the page</td>
<td>A window to choose a JSON file should be displayed</td></tr><tr>
<td>4</td>
<td colspan="2">Select a JSON file</td>
<td>The topology editor should now display the various AAS modules and connections</td></tr><tr>
<td>5</td>
<td colspan="2">Change the topology by adding an AAS component</td>
<td>The Topology should now look different from before</td></tr><tr>
<td>6</td>
<td colspan="2">Press the "Save" button</td>
<td>The JSON file should now be installed locally</td></tr><tr>
<td>7</td>
<td colspan="2">Reload the page</td>
<td>No topology should be displayed</td></tr><tr>
<td>8</td>
<td colspan="2">Load the new JSON file using the 'Load' button</td>
<td>The newly downloaded topology should look the same as before</td></tr>
</tbody>
</table>

### 6.3.3 Test case \<TC-TOPOLOGYEDITOR-UI-003>
<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-TOPOLOGYEDITOR-UI-003&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Verify topology editor user interface</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ2, REQ3, REQ4, REQ5</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies the user interface (UI) of the topology editor to ensure it meets usability and design requirements</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The topology editor UI should load without errors</td></tr><tr>
<td>2</td>
<td colspan="2">Navigate through the UI elements (Server input, search field, search button, arrow button, download button)</td>
<td>All UI elements should be responsive and visually appealing</td></tr><tr>
<td>3</td>
<td colspan="2">Perform basic interactions (drag & drop, cable connection)</td>
<td>The UI should respond smoothly and intuitively to user actions</td></tr>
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
<p><em>This test case verifies that the elements interact correctly, i.e. that the drag & drop and connections work correctly</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td></tr><tr>
<td>2</td>
<td colspan="2">Click on an AAS module in the list on the left</td>
<td>The AAS module should appear in the topology editor</td></tr><tr>
<td>3</td>
<td colspan="2">Press on the module and drag it</td>
<td>The module should follow the mouse pointer</td></tr><tr>
<td>4</td>
<td colspan="2">Click on a second AAS module in the left list</td>
<td>Two AAS modules should be in the topology editor</td></tr><tr>
<td>5</td>
<td colspan="2">Press on one connection button of each model</td>
<td>The modules should now be connected by a cable</td></tr>
</tbody>
</table>

### 6.4.2 Test case \<TC-INTERFACE-CABLES-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-INTERFACE-CABLES-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Connection of two cables</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ4, REQ5</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies that it's not possible to connect two cables</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the arrow button of two cable models</td>
<td>The two cable models should appear in the Topology Editor</td></tr><tr>
<td>3</td>
<td colspan="2">Press on one connection button of each model</td>
<td>A error message should appear and the models won't connect</td></tr>
</tbody>
</table>

## 6.5 Test suite \<TS-VALIDATION>
### 6.5.1 Test case \<TC-VALIDATION-JSON-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-VALIDATION-JSON-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Faulty topology</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">RE02, RE06</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2">
<p><em>This test case verifies that a faulty topology can't be loaded</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the 'Load' button at the top right of the page</td>
<td>A window to choose a JSON file should be displayed</td></tr><tr>
<td>2</td>
<td colspan="2">Load a faulty topology JSON</td>
<td>The System should throw an error</td></tr>
</tbody>
</table>

### 6.5.2 Test case \<TC-VALIDATION-CAPACITY-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-VALIDATION-CAPACITY-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Many models on Topology Editor</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">RE02, RE03, RE04</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2"><p><em>This test case verifies that all available models fit on the topology editor without slowing down the program</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td></tr><tr>
<td>2</td>
<td colspan="2">Click on every arrow of every model</td>
<td>All models should be displayed in the topology editor</td></tr><tr>
<td>3</td>
<td colspan="2">Press on multiple connection buttons</td>
<td>The connections should be made without being slower than normaly</td></tr><tr>
<td>3</td>
<td colspan="2">drag and drop multiple models</td>
<td>The models should be dragged without slowing down the program</td></tr><tr>
<td>4</td>
<td colspan="2">delete some models with the delete button</td>
<td>The models should be deleted without slowing down the program</td></tr>
</tbody>
</table>

### 6.5.3 Test case \<TC-VALIDATION-MODEL-003>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="4">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC-VALIDATION-MODEL-003&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="2">Wrong model</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="2">REQ02</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="2"><p><em>This test case verifies that you can't add wrong models</em></p></td></tr><tr>
<td colspan="4">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td></tr><tr>
<td>1</td>
<td colspan="2">In the project, go to the source '/SOURCE/aas-test-data-api/models'</td>
<td>The directory should be opened</td></tr><tr>
<td>2</td>
<td colspan="2">Add the faulty AAS model</td>
<td>The AAS model should be in the directory</td></tr><tr>
<td>3</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The topology editor should throw an error</td></tr>
</tbody>
</table>