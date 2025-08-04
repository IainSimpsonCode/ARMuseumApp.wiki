## ARMuseumApp.swift
This is the main file used to launch the app. This small main file declares a variable ```buttonFunctions```, which is an instance of ```ButtonFunctions()```. Then, a new window is created using ```ContentView()```, and the variable ```buttonFunctions``` is passed through to act as a global variable in any further objects hosted by the ```ContentView()``` screen.
```swift
@main

struct  ARMuseumApp: App {
	//Passed down so it can be accessed from the entire project
	@StateObject  private  var buttonFunctions =  ButtonFunctions()
	var body: some Scene {
		WindowGroup {
			ContentView()
				.environmentObject(buttonFunctions)
		}
	}
}
```


## ContentView.swift
```ContentView``` is the main UI shown to the user when in the app. This object hosts the 3 buttons shown at the bottom of the screen (```ButtonBar()```), alongside the tutorial, tutorial button, end session button and the edit mode button.
When the ```ContentView``` loads, it creates a ```NavigationView``` to help navigate the app and change pages later in the lifecycle. This ```NavigationView``` hosts a ```ZStack``` to place new objects on top of each other (along the Z-axis).
```swift
ZStack {
	//stack the UI on top of the AR Camera
	ZStack {
		...
	}.disabled(buttonFunctions.tutorialVisible) // Disable interaction when tutorial is visible

	// Show the tutorial pages above all other content
	TutorialPages()
}
```
This ```ZStack``` contains another ```ZStack``` containing all the buttons shown on the UI, as listed above, and contains the ```TutorialPages()``` which are shown above the UI buttons. 
The line ```.disabled(buttonFunctions.tutorialVisible)``` means that whilst the ```TutorialPages()``` are being shown above the UI buttons, the UI buttons can't be interacted with.

All UI components, apart from the tutorial, are shown in the second `ZStack`. This `ZStack` contains: an `ARViewContainer`, stretched to fit the whole screen using `.frame(maxWidth: .infinity, maxHeight: .infinity)` and `.edgesIgnoringSafeArea(.all)`, which handles displaying all the AR content; A `VStack` (which displays content vertically, like a column), containing a the `ButtonBar()` and a `Spacer()` which is used to push the `ButtonBar()` object to the bottom of the screen; the `EndSession()` button, `TutorialButton()` and `EditModeButton()`; the `MovingPanelButtons()` which only display when the user is moving a panel around the space; and an `ImageDetectionOverlay()` which can be used to detect the initialization image.

```swift
//AR Camera - will handle all AR related content
ARViewContainer(buttonFunctions: buttonFunctions, panelController: ARPanelController())
	.frame(maxWidth: .infinity, maxHeight: .infinity) // stretch to fill the screen
	.edgesIgnoringSafeArea(.all)

// ** Main UI elements **

//Show this VStack at the bottom of the screen
VStack {
	Spacer() // Push the buttons to the bottom
	ButtonBar()
}.edgesIgnoringSafeArea(.all)

// Other UI elements are placed on top of the AR view
EndSessionButton()

ImageDetectionOverlay()

TutorialButton()

EditModeButton()

MovingPanelButtons()
```

## ButtonBar.swift
The button bar contains 3 buttons, stacked horizontally in a `HStack`.
- Drawing button. When clicked, this triggers the function `startDrawing` in `buttonFunctions`
- Capture button. When clicked, the app will navigate to a new view called `ScreenShotView`
- Add Panel button. When clicked, the app will navigate to a new view called `AddPanelView`

```swift
HStack {
	Spacer()

	// Drawing Button
	Button(action: buttonFunctions.startDrawing) {
		ButtonBarItemDesign(iconName: "paintbrush.pointed.fill", buttonText: "Drawing")
	}

	Spacer()

	// Capture Button
	NavigationLink(destination: ScreenShotView(buttonFunctions: _buttonFunctions)) {
		ButtonBarItemDesign(iconName: "camera.fill", buttonText: "Capture")
	}

	Spacer()

	// Add Panel Button
	NavigationLink(destination: AddPanelView(buttonFunctions: _buttonFunctions, needsClosing: false)) {
		ButtonBarItemDesign(iconName: "plus.rectangle.fill.on.rectangle.fill", buttonText: "Add Panel")
	}
	.disabled(!buttonFunctions.sessionRunning)
	.opacity(buttonFunctions.sessionRunning  ?  1.0  :  0.5)

	Spacer()
}
```

## ButtonFunctions.swift
The `ButtonFunctions` class is a core controller for user interaction in the AR Museum app. It is marked as an `ObservableObject` so it can be passed down and observed by SwiftUI views, triggering UI updates when any `@Published` property changes.

This class acts as a centralized handler for all button-related functions and session logic, including adding panels, capturing images, toggling modes, and starting/stopping AR sessions. It holds references to the `ARSCNView` , the active `ARPanelController`, and the current `ShadowPanel` (used when moving a panel).

#### What is `ARSCNView`
ARSCNView is a UIKit view provided by Apple’s ARKit framework. It combines AR (Augmented Reality) tracking with 3D rendering using SceneKit.

- AR: It displays a live camera feed and tracks the device’s position/orientation in the real world.
- SCNView: It renders 3D content (nodes, models, etc.) over the camera feed using SceneKit.

arView: ARSCNView? is the main view where AR panels and other 3D objects are displayed and interacted with. It’s the core visual component for your AR experience.

### Properties
```swift
@Published var sessionRunning: Bool = false
@Published var editModeActive: Bool = false
@Published var movementModeBool: Bool = true
@Published var movingPanel: Bool = false
@Published var tutorialVisible: Bool = false
```
These are `@Published` properties, which are observed by the `SwiftUI` interface. Changes to them will cause UI updates. For example:
- `sessionRunning`: Controls when AR content can be interacted with.
- `editModeActive`: Indicates whether edit mode is currently on.
- `tutorialVisible`: Disables interaction when the tutorial is shown.
- `movingPanel`: True when a panel is being moved.
- `movementModeBool`: Used for panel movement behavior (defaulted to true).

### Functions
- `setupARView(_ arView: ARSCNView, panelController: ARPanelController)`: Initializes references to the `ARSCNView` and `ARPanelController`.
- `addPanel(text:panelColor:panelIcon:)`: Adds a new panel with the given text, color, and icon in front of the user (at Z: -0.1). If a session is running, the panel is added to the AR scene. Regardless of session state, it is stored in the panel controller’s collections.
- `captureImage() -> UIImage?`: Captures and returns a screenshot of the current AR scene. Useful for documentation or sharing.
- `startDrawing()`: Triggered by the "Drawing" button. Currently unimplemented, but reserved for future drawing functionality.
- `startSession(node:posterName:)`: Starts a session by setting `sessionRunning = true`, calling `roomSetup` to place the panels based on the detected anchor node and enabling specific room panels based on the provided `posterName`
- `refreshSession()`: Removes all currently visible panels from the scene, then re-enables all available panels by calling `enableAllPanels()` from the panel controller.
- `endSession()`: Ends the current session, sets `sessionRunning = false`, removes all panels from the scene and resets the AR session using the `resetARSession()` method
- `resetARSession()`: Fully resets the ARKit session with new configuration and redetects AR markers. This is used when the session ends or needs to be restarted.
- `toggleEditMode()`: Toggles the app between edit and view mode. Notifies each panel in the scene to switch their state by calling `editModeToggle()`.
- `movePanelButtons(option:)`: Controls the behavior of the floating shadow panel when repositioning AR panels. Sets the user’s selected option (e.g., rotate, confirm move, etc.) and calls its corresponding action.