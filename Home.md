#Welcome to the code-reference wiki!
The wiki of my every day coding.

##Webpack
create a entry.js

    require ('./angular.js');
    require ('./angular-ui-router.js');

create a bundle.js

`webpack ./entry.js bundle.js`

##Node.js http get callback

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
					obj.callb(info)
				});
			}, callBack);