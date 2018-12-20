```
/*If you want to repeat the matched character, 
rather than the class, you need to use backreferences. ([0-9])\1+ matches 222 but not 837. 
When applied to the string 833337, it matches 3333 in the middle of this string. 
If you do not want that, you need to use lookaround.*/

var str = "thi8s1 matches 222 but not 837 889 111222119 94556.";
console.log(str);
// + 1 or more
var matches = str.match(/([0-9])/g);
console.log("([0-9])", JSON.stringify(matches));
matches = str.match(/([0-9])\1/g);
console.log("([0-9])\\1", JSON.stringify(matches));
matches = str.match(/([0-9])\2/g);
console.log("([0-9])\\2", JSON.stringify(matches));
matches = str.match(/([0-9])\1+/g);
console.log("([0-9])\\1+", JSON.stringify(matches));
matches = str.match(/([0-9])\1*/g);
console.log("([0-9])\\1*", JSON.stringify(matches));
```
```
thi8s1 matches 222 but not 837 889 111222119 94556.
intro2.js:6
([0-9]) ["8","1","2","2","2","8","3","7","8","8","9","1","1","1","2","2","2","1","1","9","9","4","5","5","6"]
intro2.js:9
([0-9])\1 ["22","88","11","22","11","55"]
intro2.js:11
([0-9])\2 null
intro2.js:13
([0-9])\1+ ["222","88","111","222","11","55"]
intro2.js:15
([0-9])\1* ["8","1","222","8","3","7","88","9","111","222","11","9","9","4","55","6"]
```