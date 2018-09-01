https://regex101.com/  
https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html  

In general, a regular expression is comprised of normal characters, character classes (sets of characters), wildcard characters, and quantifiers. A normal character is matched as-is. Thus, if a pattern consists of "xy", then the only input sequence that will match it is "xy".  
Characters such as newline and tab are specified using the standard escape sequences, which begin with a \ . For example, a newline is specified by \n. In the language of regular expressions, a normal character is also called a **literal**.

A character class is a set of characters. A character class is specified by putting the characters in the class between brackets.  
**For example, the class [wxyz] matches w, x, y, or z.** 

To specify an **inverted set, precede the characters with a ^.**   
**For example, [^wxyz] matches any character except w, x, y, or z.**   

You can specify a range of characters using a hyphen.   
**For example, to specify a character class that will match the digits 1 through 9, use [1-9].**

The wildcard character is the **. (dot) and it matches any character.** Thus, a pattern that
consists of "." will match these (and other) input sequences: "A", "a", "x", and so on.

![](https://res.cloudinary.com/foodception/image/upload/v1535767991/Ggg.Github/Ggg.RegularExpressions/The_quantifiers.jpg)

**For example, the pattern "x+" will match "x", "xx", and "xxx", among others**.

***
Using Wildcards and Quantifiers  

![](https://res.cloudinary.com/foodception/image/upload/v1535769075/Ggg.Github/Ggg.RegularExpressions/Using_Wildcards_and_Quantifiers.png)
