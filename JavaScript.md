# arr.reduce
    [1,2,3,4,5].reduce(a,b => return a + b)

    [[1,2],[3,4],5].reduce(a,b => return a.concat(b))
    

# Leading zeroes
    ("0" + "4").slice(-2) //equals 04
    ("0" + "12").slice(-2) //equals 12

   **Using in a loop**

    for (x=1;x<=24;x++){
      console.log(("0" + x.toString()).slice(-2);
    }
