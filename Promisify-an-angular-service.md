    angular.module('app.service',[])

    .service('Reservation', function($http,$q){		
	// interface
	var reservation = {
	           events: [],
	           getEvents: getEvents
	       };
	return reservation;
	
	//get Events method
	function getEvents() {
		var def = $q.defer(); // Use $q to promisify
		$http.get("/rest/feed")
           .success(function(data) {
               reservation.events = data;
               def.resolve(data);
           })
           .error(function() {
               def.reject("Failed to get events");
           });
		return def.promise;
	};
	
    })