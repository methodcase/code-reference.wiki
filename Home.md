#Welcome to the code-reference wiki!
The wiki of my every day coding.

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
    // Simple GET request example :
	$http.get('/someUrl').
	  success(function(data, status, headers, config) {
	    // this callback will be called asynchronously
	    // when the response is available
	  }).
	  error(function(data, status, headers, config) {
	    // called asynchronously if an error occurs
	    // or server returns response with an error status.
	  });