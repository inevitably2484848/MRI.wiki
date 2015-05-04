#How do we get from the beginning of execution to the point at which the user can begin doing work?

####Begin state:
- The program isn't running.

####End state:
- There is a menu bar.
- There is a grid and slider on the left pane.
- There is a DICOMImage in the center pane.
- There are two DICOMImages in the right pane.
- All of the models and views are set up to talk with each other.


#How do we get from the begin state to the end state?
- Main instantiates RunMVC.
- RunMVC instantiates a new model, workspaceModel, and a new view, workspaceView.
- The workspaceModel begins in the UNDEFINED state.
- RunMVC then sets workspaceModel's state to START.
- workspaceModel notifies its observers that its state has changed.
- workspaceView should be the only one listening at this point.

####Now we need to figure out if we should create a new study or load an existing study. StartView and StartModel give the user this option. But Workspace needs to get it on the screen first.

- workspaceView gets an update of type WorkspaceModel.State. 
- It disposes (destroys) the frame. A new frame is created.
  - Actually, nothing gets destroyed at this point, because there is nothing in the frame, and because it came from the undefined state. 
- workspaceView instantiates a model, startModel, and a view, startView.
- Both startView and workspaceView are set as observers of startModel.
- startView creates three new buttons and sets itself as the ActionListener for them.
- workspaceView adds startView to the frame.

##The START state

Now there should be three buttons on the screen. To continue the user must locate a .smc file to load a study or locate a directory containing the files for a new study.

####Suppose the user clicks the Load Study button. 

- startView gets an actionEvent with the command "Load Existing Study"
- It displays a file chooser box with a .smc file filter
- If the user finds an .smc file, a Study object is loaded using a helper function in StudyUtilities.
- The Study object is not verified/validated at all here. 
- startView calls setStudy() in startModel
- If the user does not find a .smc file, we might want to call setStudy() with a null Study object anyway. When workspaceView eventually gets it, it can reset everything to the START state. If we do this, the user is less likely to run into a state we haven't created tests for.

####Suppose the user clicks the New Study button.

- startView gets an actionEvent with the command "Create New Study"
- It displays a file chooser box with a directories only filter
- If the user finds a directory, a Study object is loaded using DICOMFileTreeWalker.
- The Study object is not verified/validated at all here. 
- startView calls setStudy() in startModel
- If the user does not find a directory, we might want to call setStudy() for the same reason as above.

####Whether New Study or Load Study was clicked, both end in setStudy() getting called in startModel.

- startModel notifies its observers with the new Study object.
- startView effectively ignores the update.
- workspaceView calls setStudy() in workspaceModel

##Study Validation 

####Here is where the new Study object will be validated. Here are some conditions it must satisfy:
- It is not null.
- It contains a map (uidToImage) with at least one DICOMImage.
- It contains valid indices for the SA, 2CH, and 4CH groups.

####Suppose one or both of the first two conditions are not met. Then either the user didn't find a .smc file or a valid directory, or there was an error in loading the file/directory. 

- workspaceModel determines it does not have a valid study at all.
- It sets the current state as the START state and notifies its observers.
- workspaceView gets an update with the START state and does the same thing it did when RunMVC set the START state.

####Suppose only the third condition is not met. To continue the user needs to select the SA, 2CD, and 4CH groups. 

- workspaceModel determines that only the third condition is false.
- It sets the current state as the GROUP_SELECTION state and notifies its observers.
- workspaceView gets an update with the GROUP_SELECTION state and does nothing.
- workspaceView will actually instantiate a SelectView and SelectModel. 

#The GROUP_SELECTION state

Note: workspaceView is an observer of selectModel.

####Suppose the user clicks the "Continue" button.

- selectView gets an actionEvent with the command "Continue"
- It calls verify() on selectModel
- selectModel checks that the three selections made by the user correspond to three indices in the list of groups
- If the selections are valid, then selectModel notifies its observers with its Study object
- If they are invalid, selectModel should not notify its observers with the Study object. This is because workspaceModel will find that the third condition from above is not set, and the state will get reset to the GROUP_SELECTION STATE.

####Suppose all three conditions are met.

- workspaceModel determines that all three conditions are true.
- It sets the current state as the WORKSPACE state and notifies its observers.
- workspaceView gets an update with the WORKSPACE state.
- It instantiates a GridModel, a GridView, three ImageModels, three ImageViews, a LeftView, a CenterView, and a RightView
- The Left/Center/Right views are just "dumb" classes that can be used to delegate the work related to setting up the panes and everything for the gridView+slider on the left and the ImageViews on the center and right.
- workspaceView sets itself as an observer of the GridModel and sets the three ImageViews as observers of workspaceModel
- When gridModel's slice/time indices are updated, workspaceView can forward it to workspaceModel. Since the Study object is saved in workspaceModel, it can determine what the three new DICOMImages are and update the three ImageModels.

#The WORKSPACE state

After workspaceView sets up the panels and all of the mouse/action listeners, the software waits for user input. When a user clicks or presses a key, an event is fired, and Java calls a method in the view that was set as the listener by workspaceView. As a general rule, the view that owns the panel is the mouse/action listener for all events that happen on the panel. Below we have covered a few of the most common events, however it is by no means an exhaustive list, just some examples to get you started. 

##Events: 

####Add Contour:
- The actionPerformed method in ImageView is called.
- Depending on the type of the contour added, a different action method is called. 
- The method add new contour is called on the imageModel, with the correct contour type.

####Inner grid button pressed:
- The action is sent to the gridView and actionPerformed parses the command.
- The x and y coordinates of the button are extracted from the command string and sent to the gridModel. The gridModel then stores the indices, and notifies it’s observers of the change. Both the gridView and workspaceView are observers.
- gridView receives the new indices and then changes the currently selected button to the correct color, and then changes the button at the new indices to the selected color.
- workspaceView receives the new indices and sends them to the workspaceModel (setIndices). SetIndices loops through the current hash of ImageModels and groups. With new indices, the correct image is found in the group and sent to its respective ImageModel. Only the image is sent to the Model. From there, each imageModel updates it’s view with the new DICOM image. 

####Top grid button pressed:
- The action is sent to the gridView and actionPreformed parses the command. The column number is extracted from the command string. 
- The column index and the button that was pressed is sent to rotateColumnType. Rotate column type identifies if the current column is already marked as ED or ES by looking at the corresponding index in the group object. 
- If the column hasn’t been marked, and ED or ES is open, the column is then marked with the open one.
- If the column is already marked with either ED or ES, then it is unmarked. 

####Left mouse click in the regions with an image:
- The mouseClicked method in ImageView is called with the MouseEvent
- The (x,y) coordinates are transformed to ones that match with the current size of the image.
- This is necessary so that contours are properly scaled when the user resizes the window.
- The addControlPoint method in ImageModel is called. If there is a contour that has been previously selected, then a control point is added to it and notifyObservers is called.
If the user does
- Since ImageView is an observer of ImageModel, it gets the update and redraws the image, controlPoints for the selected contour, and all of the visible contours.

####Right mouse click in the regions with an image:
- The mouseClicked method in ImageView is called with the MouseEvent
- The (x,y) coordinates are transformed to ones that match with the current size of the image.
- This is necessary so that contours are properly scaled when the user resizes the window.
- The selectContour method in ImageModel is called.
- This method “temporarily” adds a control point where the user right-clicked, and calculates the change in length of a contour. This is done for each of the visible contours. The contour for which the length changed the least is set at the selected contour.
- The model calls notifyObservers
- Since ImageView is an observer of ImageModel, it gets the update and redraws the image, controlPoints for the selected contour, and all of the visible contours.

#Notes

    The GUI side of this project is designed using the Model-View-Controller (MVC) methodology. The way Java.swing is set up, most developers combine the Controller and View for a given object. This project also combines Controller and View for a given object.
