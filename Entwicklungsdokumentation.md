# Topology Editor
| Version | Date       | Author   | Comments                              |
| ------- | ---------- | -------- | ------------------------------------- |
| 1.0.0   | 14.05.2024 | Simon Braun / Alexander Regemann| Initial release|
|1.1.0| 16.05.2024|Simon Braun / Alexander Regemann| fixed bugs in the code|
```
tree
SOURCE
└── ecad-topologie-editor
    └── src
        └──app
           ├── detailed-view
           │   ├── detailed-view.component-html
           │   └── detailed-view.component.ts
           ├── header
           │   ├── header.component.html
           │   └── header.component.ts
           ├── model-list
           │   ├── model-list.component.html
           │   └── model-list.component.ts
           ├── topology-editor
           │   ├── topology-editor.component.html
           │   └── topology-editor.component.ts
           ├── app.component.html
           └── app.component.ts

```
# Documentation
## detailed-view
###  Imports:

* Component and Input from @angular/core: These imports are necessary to declare the class as an Angular component and to receive data from the parent component.
* AasServiceService from ../shared/aas-service.service: This import suggests that the component interacts with a service called AasServiceService, which manages Application Data Exchange (AAS) data.
* ListItemData from ../shared/list-item-data: This import defines an interface or class called ListItemData, which describes the structure of the data displayed in the component.
* NgxJsonViewerModule from ngx-json-viewer: This import refers to an external library called ngx-json-viewer, which is used to display JSON data in a tree structure.

###  Component Decorator:

* @Component: Decorates the DetailedViewComponent class as an Angular component.
* selector: Defines the CSS selector (ete-detailed-view) for this component.
* standalone: true: Uses Angular's standalone component approach and does not require a module.
* imports: Imports the NgxJsonViewerModule for later use in the template file.
* templateUrl: Defines the path to the HTML template file (./detailed-view.component.html), which describes the component's appearance.
* styleUrls: (Optional) defines the path to the SCSS stylesheet file (./detailed-view.component.scss), which styles the component's appearance.


###  Component Class:

* shownModel!: Declares a public property named shownModel with the data type ListItemData and the non-null assertion operator (!). This property receives data from the parent component using the @Input decorator.
* constructor: The component's constructor is called when it is initialized.
* aasService: AasServiceService: Injects the previously imported AasServiceService into the constructor.
* this.test = aasService.getAasModel(): Calls a method named getAasModel from the AasServiceService and assigns the result to the test property.


## header
### Imports:

* Imports from @angular/core: These are necessary for defining Angular components, event emitters, inputs, outputs, and modules.
* Material Design imports from @angular/material: These imports bring in Material Design components like toolbar, form fields, select menus, input fields, icons, buttons, and form modules.
### Component Decorator:

* @Component: Decorates the class HeaderComponent as an Angular component.
* selector: Defines the CSS selector (ete-header) for this component.
* standalone: true: Uses Angular's standalone component approach and does not require a module.
* imports: Imports all the necessary Material Design modules and the FormsModule from Angular forms.
* templateUrl: Defines the path to the HTML template file (./header.component.html), which describes the component's appearance.
* styleUrls: Defines the path to the SCSS stylesheet file (./header.component.scss), which styles the component's appearance.
### Component Class:

* editorMode: Defines an input property named editorMode with a boolean data type. This property controls the view mode of the application (editor or detail view).
* modeChange: Defines an output event emitter named modeChange of type boolean. This emitter emits the current editor mode when it changes.
* itemSearched: Defines another output event emitter named itemSearched of type string. This emitter emits the search term entered by the user.
* servers: Defines an array of strings named servers, which represents a list of available servers.
* filter: Defines a string property named filter to store the current search term.
* searchItem(): A function that emits the current filter value through the itemSearched event emitter when the user performs a search.
* changeMode(): A function that toggles the editorMode property and emits the new mode through the modeChange event emitter.

## model-list
### Imports:

* Imports from @angular/core: These are necessary for defining Angular components, event emitters, inputs, and outputs.
* CdkListboxModule, CdkListbox, CdkOption from @angular/cdk/listbox: These imports provide functionality for creating a customized listbox component.
* ScrollingModule from @angular/cdk/scrolling: This import is used for handling scrolling behavior within the listbox component if it has a large number of items.
* ListItemData from ../shared/list-item-data: This import defines the interface or class used to represent the data structure of each item in the list.
* Material Design imports from @angular/material: These imports bring in Material Design components like cards, icons, and buttons.
### Component Decorator:

* @Component: Decorates the class ModelListComponent as an Angular component.
* selector: Defines the CSS selector (ete-model-list) for this component.
* standalone: true: Uses Angular's standalone component approach and does not require a module.
* imports: Imports all the necessary modules for listbox functionality, Material Design components, and scrolling (if applicable).
* templateUrl: Defines the path to the HTML template file (./model-list.component.html), which describes the component's appearance.
* styleUrls: Defines the path to the SCSS stylesheet file (./model-list.component.scss), which styles the component's appearance.
### Component Class:

* itemSelected: Defines an output event emitter named itemSelected of type ListItemData. This emitter emits the selected list item data when the user clicks on an item.
* itemlist!: Defines an input property named itemlist of type ListItemData[] (array of ListItemData). This property receives the list of data items to be displayed from the parent component.
* currentItem!: Defines another input property named currentItem of type ListItemData. This property represents the currently selected item and is used to highlight it in the list.
* itemToAdd: Defines another output event emitter named itemToAdd of type ListItemData. This emitter emits the item to be added to the editor when the user clicks the "add" button in editor mode.
* timestamp: An array of numbers to potentially track timestamps related to events.
* editormode!: Defines an input property named editormode of type boolean. This property controls the mode of the component (editor or view).
* selectItem(listItemData: readonly ListItemData[]): A function that emits the selected item data through the itemSelected event emitter.
* addModel(listItemData: readonly ListItemData[]): A function that sets the currentItem to the selected item, emits the selected item through the itemToAdd event emitter, and potentially adds a timestamp.
* downloadModel(listItemData: readonly ListItemData[]): A function that downloads the selected item data as a JSON file.
* compareId(item1: ListItemData, item2: ListItemData): A function used by the cdkListbox to compare items. It compares the id properties of two ListItemData objects.
* getFontIcon(): A function that returns the appropriate font icon based on the editormode property. It returns "arrow_forward" in editor mode (presumably for adding an item) and "download" in view mode.
## topology-editor
### Imports:

* Imports from @angular/core: These are necessary for defining Angular components, event emitters, inputs, outputs, lifecycle hooks.
* ModelListComponent from ../model-list/model-list.component: This imports the model list component, used to display a list of available topology items.
* Drag and Drop functionality imports from @angular/cdk/drag-drop: These imports enable drag-and-drop functionality for the topology items.
* NgForOf from @angular/common: This import is used for iterating over the list of topology items in the template.
* Material Design imports from @angular/material: These imports bring in Material Design icons and buttons.
* Other imports:
* TopologyItem and Connection from ../shared/topology-item and ../shared/connection: These interfaces or classes define the structure of data for topology items and connections between them.
* connect from 'rxjs' (not used in the provided code snippet).
### Component Decorator:

* @Component: Decorates the class TopologyEditorComponent as an Angular component.
* selector: Defines the CSS selector (ete-topology-editor) for this component.
* standalone: true: Uses Angular's standalone component approach and does not require a module.
* imports: Imports all the necessary modules for drag-and-drop, list rendering, Material Design components, and potentially RxJS (usage not shown here).
* templateUrl: Defines the path to the HTML template file (./topology-editor.component.html), which describes the component's appearance.
* styleUrls: Defines the path to the SCSS stylesheet file (./topology-editor.component.scss), which styles the component's appearance.
### Component Class:

* current Connector: A property to store the currently active connector (button clicked to start a connection).
* logDrop(distance: Point, topologyItem: TopologyItem): A function used for logging the movement of a dragged topology item (not directly related to connection editing).
* @Input() topologyItems: An input property to receive the list of topology items from the parent component.
* @Output() itemRemoved: An output event emitter to signal the removal of a topology item.
* removeItem(item: TopologyItem): A function that removes a topology item, emits the item ID through the itemRemoved event emitter, and removes any associated connections.
* @Input() initialConnections: An input property to receive initial connections between topology items from the parent component.
* @Output() saveConnections: An output event emitter to send the final list of connections when the editor is saved.
* connections: An array to store the current connection objects between topology items.
* draw(point: number, itemId: number): A function that handles the creation of a connection. It takes a point (presumably corresponding to a button on a topology item) and the item ID as input. It checks the current connector state and creates or removes connections accordingly.
* redraw(itemId: number): A function that redraws connections associated with a specific item when its position changes due to dragging.
* ngOnDestroy(): A lifecycle hook that is called when the component is destroyed. It removes all connection leader lines and emits the final list of connections through the saveConnections event emitter.
* ngAfterViewInit(): A lifecycle hook that is called after the component's view is initialized. It uses a timeout to wait for the DOM to be ready and then creates leader lines for the initial connections.
* connectorEquals(a: Connector | null, b: Connector | null): A helper function to compare two connector objects (used for checking if connections already exist).
## app
### Component Structure:

* This component represents the root component of the application (app-root).
* It uses Angular's standalone components approach, eliminating the need for a separate module file.
* It imports necessary components for the application layout and functionality:
* HeaderComponent: Provides the application header with search and view mode switching functionalities.
* ModelListComponent: Displays a list of model items with selection and add-to-editor capabilities.
* TopologyEditorComponent: Provides a visual editor for creating connections between topology items.
* DetailedViewComponent: displays detailed information about a selected model item.
* It also imports services and data structures:
* AasServiceService: interacts with a backend service (AAS service) to fetch data.
* ListItemData: Interface or class defining the structure of data for list items.
* TopologyItem: Interface or class defining the structure of data for topology items.
* Connection: Interface or class defining the structure of data for connections between topology items.
### Component Class:

* savedConnections: Stores the final set of saved connections after editing.
* title: Application title.
* editorMode: Boolean flag to control the view mode (editor or detail).
* shownModel: Stores the currently selected model item data.
* itemList: Stores the list of model items retrieved from the service.
* idIncrementor: Used to generate unique IDs for topology items.
* Methods related to model items:
* switchShownModel(listItemData: ListItemData): Updates the shownModel with the selected item data.
* addItemToEditor(listItemData: ListItemData): Adds the selected item to the topology editor with a generated ID and initial position.
* removeItem(id: number): Removes a topology item based on its ID.
* filterItems(filter: string): Fetches the list of items based on a search filter using the AAS service.
* topologyItems: Stores the list of topology items displayed in the editor.
* switchMode(): Toggles the editor mode.
* saveConnections(connections: Connection[]): Saves the final set of connections after editing in the topology editor.
* constructor(private service: AasServiceService): Initializes the component and fetches the initial list of items using the service.
### Component Template:

* The template uses Angular directives to display components and manage data flow.
* ete-header: Displays the header component with event bindings for search, editor mode changes, and passing the current mode.
* #selectedItem and #itemToAdd: Template references for the ModelListComponent to access its selected item and add functionality.
* Conditional rendering using @if directive:
* In editor mode, the ete-topology-editor component is displayed with topology items, removal functionality, saving connections, and initial connections based on savedConnections.
* In detail view mode, the ete-detailed-view component is displayed with the shownModel data.
# Summary
### 1. HeaderComponent (header.component.ts not provided):

* Controls the application header section.
* Receives the editor mode from the parent component.
* Allows users to switch between edit and detail views.
* Provides a search functionality by emitting the search term through an event emitter.
* Uses Material Design components for styling.
### 2. ModelListComponent (model-list.component.ts):

* Represents a list of model items.
* Receives the list data and the current selection from the parent component.
* Displays the list items using Material Design cards.
* Allows users to select items.
* Provides functionalities based on the editor mode:
* In editor mode, users can add selected items to the editor.
* In view mode, users can download the selected item data as a JSON file.
### 3. TopologyEditorComponent (topology-editor.component.ts):

* Represents a topology editor for visually creating connections between items.
* Receives the list of topology items and initial connections from the parent component.
* Allows users to:
* Drag and drop topology items to change their positions.
* Click on buttons on a topology item to initiate connection creation.
* Remove existing connections.
* Remove topology items (which also removes associated connections).
* Manages connections using connector objects and leader lines (uses a third-party library).
* Emits events to signal changes (item removal, saving connections).
### 4. AppComponent (app.component.ts):

* The root component of the application.
* Manages the application state (editor mode, selected item, connections).
* Interacts with an AAS service (backend service) to fetch data.
* Coordinates communication between child components.
* Controls the content displayed based on the editor mode (editor or detail view).