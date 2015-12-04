#ES5 Solution

    "use strict";

    var arr = [1, 2, 3, 4, 5, 6, 7, 8, 9];
    var look = [4, 2, 6];
    var ans = arr.filter(function (v) {
      if (look.indexOf(v) > -1) return v;
    });
    console.log(ans);

#ES6 Solution

    let arr = [1,2,3,4,5,6,7,8,9];
    let look = [4,2,6];
    let ans = arr.filter(v => {
      if (look.indexOf(v) > -1)
        return v;
    });
    console.log(ans);