# Current Data Setup
Currently, all key data is hardcoded into the source files. This includes all the text options and images for panels, the tutorial panels and poster/marker details.

This means that the app functions well in a demo environment, but cannot be scaled or changed without increased difficulty and time, and without having multiple versions of source code deployed at a time, each with different panels and descriptions hardcoded.

## Static Data
Below are all instances in the current app where static data is used, rather than getting data from a database or suitably documented constants.
### ButtonFunctions.swift
- `startSession()`: poster names and the panels within `panelController` they link to are all hardcoded
### ImageDetection.swift
- `var rooms`: room names are hardcoded into a list
### PanelCreationView.swift
- `let exhibits`: sample/test exhibits are hardcoded in a list
### TutorialPages.swift
- `var body`: text to display on the tutorial is hardcoded/used as magic numbers. At minimum should be stored in a constant variable

# Data Plan
The plan for development is to have all data stored on a cloud database, that can be easily accessed and modified. This will allow for new panels to be added easily, existing panels to be changed, and can allow us to have the same source code access different information from the cloud based on the location it is operating in. 

For the database, MongoDB will be utilized. This is thanks to it's flexible structure, allowing for panels to have different fields such as images, text, URL's that may be present on some, but not all, panels. MongoDB also allows for powerful querying, allowing the app to filter the correct information based on fields such as museum name where only assets related to a specific museum/location will be returned.

## Proposed Data Structure
### Database Structure
- MuseumAR Database
  - Museum Metadata
  - Community Session Metadata
  - Panel Data
  - Curator Panel Layouts
  - Community Moved Panels

### Database Collections
- Museum Metadata: This collection stores data on all the museums and locations that use the app. This includes details such as their name, location, and who the curators are. This data is used to filter the data in the remaining collections.
- Community Session Metadata: This collection stores the details on all available community sessions. This data is used to allow other users to see which sessions are active, and join community sessions. This collections would also store information such as a password to join a community session, the number of people in a session, etc. Once a session ends, its record is deleted from this collection.
- Panel Data: This collection stores the data (including text, images, URL's, etc) for all available panels. This is used by the app to populate the library of panels without having the panel data hardcoded. Documents in this collection do **not** store position data; the positioning of panels is handled in Curator Panel Layouts and Community Moved Panels.
- Curator Panel Layouts: This collection stores the default positions of the panels, based on where the curator has placed the panels from Panel Data. When the user first loads the app in a specific room, the panels will be loaded based on these positions, until they choose to move the panels.
- Community Moved Panels: This collection will record if any of the panels from Curator Panel Layouts has been moved in a community session. Other users within a community will be able to see these changes by accessing the positions in this collection, and overriding any positions from the Curator Panel Layouts. 