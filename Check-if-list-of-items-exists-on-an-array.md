#ES5 Solution

    "use strict";

    var arr = [1, 2, 3, 4, 5, -1, 0, 6, 7, 8, 9];
    var look = [0, 4, 2, 6, -1];
    var ans = arr.filter(function (v) {
      return look.indexOf(v) > -1;
    });
    console.log(ans);

#ES6 Solution

    let arr = [1,2,3,4,5,-1,0,6,7,8,9];
    let look = [0,4,2,6,-1];
    let ans = arr.filter(v => look.indexOf(v) > -1 );
    console.log(ans);