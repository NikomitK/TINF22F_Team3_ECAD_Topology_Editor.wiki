| Version | Date       | Author        | Comments                                   |
| ------- | ---------- | --------      | ------------------------------------------ |
| 1.0.0   | 01.05.2024 | Sven Sendke   | Started Document, added layout             |
| 2.0.0   | 01.05.2024 | Sven Sendke   | Added Scope, Definitions and Test objects  |
| 3.0.0   | 16.05.2024 | Sven Sendke   | Added the testcases                        |
| 4.0.0   | 16.05.2024 | Sven Sendke   | Test cases executed                        |
| 5.0.0   | 01.06.2024 | Sven Sendke   | Fixed some errors                          |

# Table of Contents

1. [Scope](#1-scope)
2. [Test Objects](#2-test-objects)
3. [Results of Test Cases](#3-results-of-test-cases)
    - [3.1 Results Test Suite \<TS-SERVER>](#31-results-test-suite-ts-server)
        - [3.1.1 Results Test Case \<TC-SERVER-SETUP-001>](#311-results-test-case-tc-server-setup-001)
        - [3.1.2 Results Test Case \<TC-SERVER-CONNECTION-002>](#312-results-test-case-tc-server-connection-002)
    - [3.2 Results Test Suite \<TS-TOPOLOGYEDITOR>](#32-results-test-suite-ts-topologyeditor)
        - [3.2.1 Results Test Case \<TC-TOPOLOGYEDITOR-INTEGRATION-001>](#321-results-test-case-tc-topologyeditor-integration-001)
        - [3.2.2 Results Test Case \<TC-TOPOLOGYEDITOR-JSON-002>](#322-results-test-case-tc-topologyeditor-json-002)
        - [3.2.3 Results Test Case \<TC-TOPOLOGYEDITOR-UI-003>](#323-results-test-case-tc-topologyeditor-ui-003)
    - [3.3 Results Test Suite \<TS-INTERFACE>](#33-results-test-suite-ts-interface)
        - [3.3.1 Results Test Case \<TC-INTERFACE-FUNCTIONALITIES-001>](#331-results-test-case-tc-interface-functionalities-001)
        - [3.3.2 Results Test Case \<TC-INTERFACE-CABLES-002>](#332-results-test-case-tc-interface-cables-002)
    - [3.4 Results Test Suite \<TS-VALIDATION>](#34-results-test-suite-ts-validation)
        - [3.4.1 Results Test Case \<TC-VALIDATION-JSON-001>](#341-results-test-case-tc-validation-json-001)
        - [3.4.2 Results Test Case \<TC-VALIDATION-CAPACITY-002>](#342-results-test-case-tc-validation-capacity-002)
        - [3.4.3 Results Test Case \<TC-VALIDATION-MODEL-003>](#343-results-test-case-tc-validation-model-003)
4. [Conclusion](#4-conclusion)

# 1. Scope
The System Test Report (STR) records the results of tests derived from the System Test Plan (STP). It includes the test cases outlined in the STP and the corresponding results obtained from executing the test plan.

# 2. Test objects
The following test object will be examined:
| Ref.-Id | Product Number              | Product Name          | Product Description                                |
| ------- | --------------------------- | --------------------- | -------------------------------------------------- |
| 1       | Build v0.9 (commit cc2da04) | ECAD Topology Editor  | Web-based Topology Editor for AAS Model Assembly   |

# 3. Results of test cases
## 3.1 Results Test suite \<TS-SERVER>
### 3.1.1 Results Test case \<TC-SERVER-SETUP-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-SERVER-SETUP-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Verify AAS Topology Editor </td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ1</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies if the AAS Topology Editor can be started.</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Clone Repository with 'git clone https://github.com/NikomitK/TINF22F_Team3_ECAD_Topology_Editor.git'</td>
<td>Github repository should be cloned</td>
<td>The project is now cloned locally</td></tr><tr>
<td>2</td>
<td colspan="2">Use the cd command to move through the console to the 'SOURCE' directory within the repository using 'cd .\SOURCE\' and then 'cd .\ecad-topologie-editor\</td>
<td>The console should be in the 'ecad-topology-editor' directory</td>
<td>The console is in the 'ecad-topology-editor' directory</td></tr><tr>
<td>3</td>
<td colspan="2">Run the following command in the console 'npm install'</td>
<td>Node packages should be installed</td>
<td>Node packages are installed in the project</td></tr><tr>
<td>4</td>
<td colspan="2">Run the following command in the console 'ng serve'</td>
<td>The local server should be launched</td>
<td>The local server is launched</td></tr><tr>
<td>5</td>
<td colspan="2">Go to the browser and open 'http://localhost:4200/'</td>
<td>localhost should be opened on port 4200</td>
<td>The project is open on port 4200</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">PASS</td>
</tr>
</tbody>
</table>

### 3.1.2 Results Test case \<TC-SERVER-CONNECTION-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-SERVER-CONNECTION-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Verify AAS Server Setup</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ1</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies the setup of AAS server with basic models, including devices and connections with ECAD submodel information</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The AAS topology editor should load</td>
<td>The AAS topology editor loaded</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the input 'Server' in the header</td>
<td>The different server option should appear</td>
<td>The three options "test", "test2" and "test3" appear</td></tr><tr>
<td>3</td>
<td colspan="2">Select the first server</td>
<td>The different AAS models should appear on the left side</td>
<td>Only the models that were already in the list are here, server isn't implemented</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">FAIL</td>
</tr>
</tbody>
</table>

## 3.2 Results Test suite \<TS-TOPOLOGYEDITOR>
### 3.2.1 Results Test case \<TC-TOPOLOGYEDITOR-INTEGRATION-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-TOPOLOGYEDITOR-INTEGRATION-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Topology editor window</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ2, REQ3</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies the placement of the topology editor and if the items are displayed as they should</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The AAS topology editor should load</td>
<td>The AAS topology editor loaded</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td>
<td>The topology editor is open</td></tr><tr>
<td>3</td>
<td colspan="2">Click the arrow on an AAS module</td>
<td>The module should appear in the topology editor</td>
<td>The module is displayed correctly in the topology editor</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">PASS</td>
</tr>
</tbody>
</table>

### 3.2.2 Results Test case \<TC-TOPOLOGYEDITOR-JSON-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-TOPOLOGYEDITOR-JSON-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Load and save JSON-file</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ6</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies the ability to save and load a connection model in JSON format</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The AAS topology editor should load</td>
<td>The AAS topology editor loaded</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td>
<td>The topology editor is open</td></tr><tr>
<td>3</td>
<td colspan="2">Click on the 'Load' button at the top right of the page</td>
<td>A window to choose a JSON file should be displayed</td>
<td>There is no 'Load' button</td></tr><tr>
<td>4</td>
<td colspan="2">Select a JSON file</td>
<td>The topology editor should now display the various AAS modules and connections</td>
<td>No window to open a JSON file is shown</td></tr><tr>
<td>5</td>
<td colspan="2">Change the topology by adding an AAS component</td>
<td>The topology should now look different from before</td>
<td>The topology couldn't be changed</td></tr><tr>
<td>6</td>
<td colspan="2">Press the 'Save' button</td>
<td>The JSON file should now be installed locally</td>
<td>There is no 'Save' button</td></tr><tr>
<td>7</td>
<td colspan="2">Reload the page</td>
<td>No topology should be displayed</td>
<td>No topology is displayed as expected</td></tr><tr>
<td>8</td>
<td colspan="2">Load the new JSON file using the 'Load' button</td>
<td>The newly downloaded topology should look the same as before</td>
<td>There is no 'Load' button</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">FAIL</td>
</tr>
</tbody>
</table>

### 3.2.3 Results Test case \<TC-TOPOLOGYEDITOR-UI-003>
<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-TOPOLOGYEDITOR-UI-003&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Verify Topology Editor User Interface</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ2, REQ3, REQ4, REQ5</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies the user interface (UI) of the topology editor to ensure it meets usability and design requirements</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The topology editor UI should load without errors</td>
<td>There is no error in the topology editor console or on the page</td></tr><tr>
<td>2</td>
<td colspan="2">Navigate through the UI elements (Server input, search field, search button, arrow button, download button)</td>
<td>All UI elements should be responsive and visually appealing</td>
<td>All UI elements are responsive, fast and visually appealing</td></tr><tr>
<td>3</td>
<td colspan="2">Perform basic interactions (drag & drop, cable connection)</td>
<td>The UI should respond smoothly and intuitively to user actions</td>
<td>The UI responded smoothly and intuitively to user actions</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">PASS</td>
</tr>
</tbody>
</table>

## 3.3 Results Test suite \<TS-INTERFACE>
### 3.3.1 Results Test case \<TC-INTERFACE-FUNCTIONALITIES-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-INTERFACE-FUNCTIONALITIES-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Drag & drop and connections functionalities</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ3, REQ4</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies that the elements interact correctly, i.e. that the drag & drop and connections work correctly</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td>
<td>The topology editor is open</td></tr><tr>
<td>2</td>
<td colspan="2">Click on an AAS module in the list on the left</td>
<td>The AAS module should appear in the topology editor</td>
<td>The AAS module appeared in the topology editor</td></tr><tr>
<td>3</td>
<td colspan="2">Press on the module and drag it</td>
<td>The module should follow the mouse pointer</td>
<td>The module follows the mouse pointer</td></tr><tr>
<td>4</td>
<td colspan="2">Click on a second AAS module in the left list</td>
<td>Two AAS modules should be in the topology editor</td>
<td>The two AAS modules are in the topology editor</td></tr><tr>
<td>5</td>
<td colspan="2">Press on one connection button of each model</td>
<td>The modules should now be connected by a cable</td>
<td>The modules are connected by a cable</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">PASS</td>
</tr>
</tbody>
</table>

### 3.3.2 Results Test case \<TC-INTERFACE-CABLES-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-INTERFACE-CABLES-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Connection of two cables</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ4, REQ5</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies that it's not possible to connect two cables</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td>
<td>The topology editor is open</td></tr><tr>
<td>2</td>
<td colspan="2">Click on the arrow button of two cable models</td>
<td>The two cable models should appear in the topology editor</td>
<td>The two cable models are in the topology editor</td></tr><tr>
<td>3</td>
<td colspan="2">Press on one connection button of each model</td>
<td>A error message should appear and the models won't connect</td>
<td>Cable models can be connected together</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">FAIL</td>
</tr>
</tbody>
</table>

## 3.4 Results Test suite \<TS-VALIDATION>
### 3.4.1 Results Test case \<TC-VALIDATION-JSON-001>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-VALIDATION-JSON-001&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Faulty topology</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">RE02, RE06</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies that a faulty topology can't be loaded</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the 'Load' button at the top right of the page</td>
<td>A window to choose a JSON file should be displayed</td>
<td>There is no 'Load' button</td></tr><tr>
<td>2</td>
<td colspan="2">Load a faulty topology JSON</td>
<td>The System should throw an error</td>
<td>No faulty JSON can be loaded</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">FAIL</td>
</tr>
</tbody>
</table>

### 3.4.2 Results Test case \<TC-VALIDATION-CAPACITY-002>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-VALIDATION-CAPACITY-002&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Many models on topology editor</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">RE02, RE03, RE04</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4"><p><em>This test case verifies that all available models fit on the topology editor without slowing down the program</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">Click on the button 'Editormodus'</td>
<td>The topology editor should open</td>
<td>The topology editor is open</td></tr><tr>
<td>2</td>
<td colspan="2">Click on every arrow of every model</td>
<td>All models should be displayed in the topology editor</td>
<td>All models are displayed in the topology editor</td></tr><tr>
<td>3</td>
<td colspan="2">Press on multiple connection buttons</td>
<td>The connections should be made without being slower than normaly</td>
<td></td></tr><tr>
<td>3</td>
<td colspan="2">drag and drop multiple models</td>
<td>The models should be dragged without slowing down the program</td>
<td>The models are dragged and didn't slow down the program</td></tr><tr>
<td>4</td>
<td colspan="2">delete some models with the delete button</td>
<td>The models should be deleted without slowing down the program</td>
<td>The models got deleted without slowing down the program</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">PASS</td>
</tr>
</tbody>
</table>

### 3.4.3 Results Test case \<TC-VALIDATION-MODEL-003>

<table role="table">
<colgroup><col><col><col><col></colgroup><thead><tr>
<th colspan="5">Test case</th></tr></thead><tbody><tr>
<td colspan="2">ID:</td>
<td colspan="4">&lt;TC-VALIDATION-MODEL-003&gt;</td></tr><tr>
<td colspan="2">Name:</td>
<td colspan="4">Wrong model</td></tr><tr>
<td colspan="2">Req. -ID:</td>
<td colspan="4">REQ02</td></tr><tr>
<td colspan="2">Description:</td>
<td colspan="4">
<p><em>This test case verifies that you can't add wrong models</em></p></td></tr><tr>
<td colspan="5">Test steps</td></tr><tr>
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
<td>Actual result</td></tr><tr>
<td>1</td>
<td colspan="2">In the project, go to the source '/SOURCE/aas-test-data-api/models'</td>
<td>The directory should be opened</td>
<td>The directory '/SOURCE/aas-test-data-api/models' is open</td></tr><tr>
<td>2</td>
<td colspan="2">Add the faulty AAS model</td>
<td>The AAS model should be in the directory</td>
<td>The AAS model is in the directory</td></tr><tr>
<td>3</td>
<td colspan="2">Open the topology editor in a supported browser</td>
<td>The topology editor should throw an error</td>
<td>No error message is shown</td></tr>
</tbody>
</table>


<table role="table">
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th colspan="1">Test data:</th>
<th colspan="3">TD-001</th>
</tr>
</thead>
<tbody>
<tr>
<th colspan="1">Dataset</th>
<th colspan="1">JSON</th>
<th colspan="1">Expected result</th>
<th colspan="1">Actual result</th>
</tr>
<tr>
<td colspan="1">01</td>
<td colspan="1">testjson.json</td>
<td colspan="1">PASS</td>
<td colspan="1">FAIL</td>
</tr>
<tr>
<td colspan="1">02</td>
<td colspan="1">58160.json</td>
<td colspan="1">PASS</td>
<td colspan="1">FAIL</td>
</tr>
<tr>
<td colspan="1">03</td>
<td colspan="1">testjson_f.json</td>
<td colspan="1">FAIL</td>
<td colspan="1">FAIL</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td colspan="1">Tester</td>
<td colspan="3">Sven Sendke</td>
</tr>
<tr>
<td colspan="1">Date</td>
<td colspan="3">16.05.2024</td>
</tr>
<tr>
<td colspan="2">Testcase Result</td>
<td colspan="2">FAIL</td>
</tr>
</tbody>
</table>

# 4. Conclusion
In summary, the test results show a mixed outcome across the test suites. Although many test cases in the <TS-SERVER> and <TS-TOPOLOGYEDITOR> suites passed successfully, we faced challenges due to unimplemented JSON functionality. Moving forward, resolving these outstanding implementations should result in a fully operational and reliable AAS Topology Editor.