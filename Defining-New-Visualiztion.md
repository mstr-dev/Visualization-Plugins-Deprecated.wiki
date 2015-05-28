###How it works
General process of rendering visualization can be split into 2 parts:

1.  Server side - Java  
    1. prepares data for the visualization, and passes it to client side as a JSON string,
    1. displaying new visualization as an option in Microstrategy Web,
1.  Client side - JavaScript  
    1. based on data received from server javascript renders visualization,
    1. controls actions on visualization.


###Required steps
This is an abstract list of steps to perform.

1.  As standard, create plugin folder under `{Web Folder}/plugins`
2.  In plugin folder create js file which will hold client side visualization code. File should be placed in `{web folder}/plugins/{plugin}/javascript/mojo/js/source`
3.  Create stylecatalog.xml in `{web folder}/plugins/{plugin}/WEB-INF/xml`, in stylecatalog define style for rendering visualization,
4.  Create visualizations.xml in `{web folder}/plugins/{plugin}/WEB-INF/xml/config` and define new visualization  in it.


| File name | location | Description |
|-----------|----------|-------------|
|MstrVisTemplate.js|Javascript/mojo/js/source|Javascript code responsible for rendering visualization|
|global.css|style|CSS file, should contain any related to visualization styling, for this sample it is empty|
|Html5ViPage.css|style|CSS file for rules responsible for setting custom icon on Visualization gallery on Dashboard page|
|styleCatalog.xml|WEB-INF/xml|Contains definition of style responsible for rendering visualization.|
|Visualizations.xml|WEB-INF/xml/config|Contains definition of visualization|