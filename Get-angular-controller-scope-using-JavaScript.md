## If you need to get the controller scope programatically.
 
     var appScope = angular.element(appElement).scope();
     var controllerScope = appScope.$$childHead;
     console.log(controllerScope.today); 