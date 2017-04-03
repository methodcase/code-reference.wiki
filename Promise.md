# Return a new Promise function
    const someFunc () => {
      return new Promise(function(resolve, reject){
         resolve('Lol')
      });
    }
    someFunc().then(res => console.log(res))

# Calling a promise inside a loop
    const arr = [1,2,3,4,5]
    Promise.all(arr.map(item => {
      return somePromise();
    }))
    .then(result => console.log(result));

# Using Promise.resolve()
    Promise.resolve('Lol')

# Flatten Promise
    getUserInfo()
    .then(info => {
       return getStatusCode(info) // call getStatusCode promise, then return
    })
    .then(status => {
       return getStatusDetails(status) // call getStatusDetails promise, then return
    }).
    then(details => {
      console.log(details);
    })
