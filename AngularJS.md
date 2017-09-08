# AngularJS FrontEnd Developer Guide
## Project Directory Hierarchy
Revature Housing Management System directory is structured to group folders by components.  This is done in order to group the responsibilities together and allow for more efficient workflow.  

Each component will have its own folder that will contain a component’s:
html file
javascript controller file
css file
subcomponents

WebApp
index.html
app.js
app.css
SideNav
sidenav.html
sidenavController.js
Dashboard
dashhboard.html
## Component Diagram
The index.html holds the primary ui-view that will load by default the Sidenav. The Sidenav contains a ui-view that will switch the content of Components.  Each Component can contain ui-views of their own should they be required. Each Component is in charge of managing the contents of the Toolbar.



## Visual Framework
Revature Housing Management System uses Google’s Material Design for it’s visual library framework instead of bootstrap.  The system is designed to worry less about design and more about implementation.  Resources:

https://material.io/guidelines/. 
Detailed information on how everything is done and why among with examples of the proper and improper use
https://material.angularjs.org/latest/
AngularJS implementation of Material Design.  Contains code snippets to implement with current application
https://www.uplabs.com/material
Provides some inspiration on the implementation and uses of Material Design.

## Creating a new Component
Create new folder that will contain the new Component
Create html file that will contain the partial html file for the component
Create the javascript file that will contain the logic that will manage the partial:
angular.module('rhmsApp').controller('CONTROLLER_NAME', ['$scope', DEPENDENCIES, function($scope, DEPENDENCIES){ CODE }]);

Add the new Component to the stateprovider located in the app.js file:
	.state('COMPONENT.SUBCOMPONENT’,{  url:'/URL',
  		templateUrl: '/PATH/TO/COMPONENT.HTML'
});

Add ui-sref tag to the state you provide on step 4 where you want the link to exist.  The SideNav will load them dynamically.  You declare the link on $scope.menu
	{
   link : '.COMPONENT',
   title: 'TITLE_TO_APPEAR_ON_SIDENAV',
   icon: 'MATERIAL_DESIGN_ICON'
},

Add the componentController.js file into the bottom of the index.html file.

