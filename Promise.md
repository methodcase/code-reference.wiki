# Return a new Promise function
    const someFunc () => {
      return new Promise(function(resolve, reject){
         resolve('Lol')
      });
    }

   someFunc().then(res => console.log(res))

# Calling a promise inside a loop
    Promise.all(arr.map(item => {
      return somePromise();
    }))
    .then(result => console.log(result));

# Using Promise.resolve()
    Promise.resolve('Lol')
