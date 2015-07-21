## If you need to get the controller scope programatically.
 
     var appElement = document.querySelector('[ng-app=myApp]');
     var appScope = angular.element(appElement).scope();
     var controllerScope = appScope.$$childHead;
     console.log(controllerScope.today);