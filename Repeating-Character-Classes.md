* Title:	Regexp Tutorial - Character Classes or Character Sets
  * Url:	https://www.regular-expressions.info/charclass.html

![](https://camo.githubusercontent.com/ac8a6acd554104f52306d1bb7b776878f6ebc608/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f666f6f6463657074696f6e2f696d6167652f75706c6f61642f76313533353736373939312f4767672e4769746875622f4767672e526567756c617245787072657373696f6e732f5468655f7175616e746966696572732e6a7067)

```
/*If you repeat a character class by using the ?, * or + operators, 
you're repeating the entire character class. 
You're not repeating just the character that it matched. 
The regex [0-9]+ can match 837 as well as 222.*/

var str = "The regex [0-9]+ can match 837 as well as 222 4444*";
console.log(str);
// + 1 or more
var matches = str.match(/[0-9]+/g);
console.log(JSON.stringify(matches));
matches = str.match(/([0-9])\1/g);
console.log(JSON.stringify(matches));
```
```
The regex [0-9]+ can match 837 as well as 222 4444*
intro.js:6
["0","9","837","222","4444"]
intro.js:9
["22","44","44"]
```
***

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