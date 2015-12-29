	var app = angular.module('filters', []);
	app.controller('demo', function($scope){  
	  $scope.myString = "the quick brown fox jump over the lazy dog";
	})
	app.filter('trim', ['$filter', function($filter) {
	   return function(input, limit) {
		  limit = (limit) ? limit : 3;
		  return words = input.split(' ').filter(function(v,i){
			return (i < limit) ? v : null; 
		  }).join(' ') + ((input.split(' ').length > limit) ? ' ...' : '');               
	   };  
	}]);