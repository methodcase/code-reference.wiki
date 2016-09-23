# Return a new Promise function
    const someFunc () => {
      return new Promise(function(resolve, reject){
         resolve('Lol')
      });
    }

# Calling a promise inside a loop
    Promise.all(arr.map(item => {
      return somePromise();
    }))
    .then(result => console.log(result));

# Using Promise.resolve()
    Promise.resolve('Lol')
