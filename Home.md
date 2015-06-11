#Welcome to the code-reference wiki!
The wiki of my every day coding.

## Angular Custom Directives
    .directive('myCustom', function() {

    function drawCustom(name){
      return "<div>Hello "+ name+"</div>";
    }

    return {
      restrict: "A",
      template: "",
      scope: {
        name: '@'      
      },
    controller: function ($scope) {
        // you controller logic goes here
    },
    link: function ($scope, element, attrs) {
        // DOM manipulation and scope access available
        console.log($scope.name)
        element.html(drawCustom($scope.name))
    }
    };

    When used <span myCustom name="Batman"/>

## Leading zeroes in JavaScript

    ("0" + "4").slice(-2) //equals 04
    ("0" + "12").slice(-2) //equals 12

  **Using in a loop**

    for (x=1;x<=24;x++){
      console.log(("0" + x.toString()).slice(-2);
    }

##Webpack
create an entry.js then type the code below then save.

    require ('./angular.js');
    require ('./angular-ui-router.js');

to create a bundle.js type this command

    webpack ./entry.js bundle.js
website: [http://webpack.github.io/docs/tutorials/getting-started/](http://webpack.github.io/docs/tutorials/getting-started/)
##Node.js http.get callback
	var http = require('http');
	var options = {
	'hostname': 'api.reddit.com',
	'port': 80,
	'path': '/hot',
	'method': 'GET',
	'headers': {'user-agent': 'Mozilla/5.0'}
	}
	
	var callBack = function(d){
		d.data.children.map(function(a){
			res.send(a.data.title);
		});
	}

	http.get(options, function(res){
		console.log(res.statusCode)
		var body = '';
		res.on('data', function(chunk){
			body += chunk
		});
		res.on('end', function(){
			var info = JSON.parse(body);
			callBack(info)
		});
	}, callBack);
##Angular http.get
	$http.get('/rest').
	  success(function(data, status, headers, config) {	    
	  }).
	  error(function(data, status, headers, config) {
	  });
## countWatchers
counts the number of watchers in an angular app, paste anywhere on the page, then type `countWatchers()` on the browser console.

    countWatchers = function() {
      var watchers, elementsWithScope, scope, i, len;
      watchers = 0;
      elementsWithScope = document.querySelectorAll('.ng-scope');
      for (i = 0, len = elementsWithScope.length; i < len; i++) {
        scope = angular.element(elementsWithScope[i]).scope();
        if (scope.$$watchers != null) {
          watchers += scope.$$watchers.length; 
        } 
      } 
      return watchers;
    };

## Random String using JavaScript
	
    Math.random().toString(36).substr(2, 5)