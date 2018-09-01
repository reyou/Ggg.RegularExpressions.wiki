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
### Using Wildcards and Quantifiers  

![](https://res.cloudinary.com/foodception/image/upload/v1535769075/Ggg.Github/Ggg.RegularExpressions/Using_Wildcards_and_Quantifiers.png)

![](https://res.cloudinary.com/foodception/image/upload/v1535769326/Ggg.Github/Ggg.RegularExpressions/Using_Wildcards_and_Quantifiers_2.png)

Only one match is found, and it is the longest sequence that begins with e and ends withd. You might have expected two matches: "extend" and "end". The reason that the longer sequence is found is that, by default, find() matches the longest sequence that fits the pattern. **This is called greedy behavior**. You can specify reluctant (unwilling) behavior by adding the **? quantifier** to the pattern, as shown in this version of the program. **It causes the shortest**
**matching pattern to be obtained**.

```
class RegExpr6 {
    public static void main(String args[]) {
// Use reluctant matching behavior.
        Pattern pat = Pattern.compile("e.+?d");
        Matcher mat = pat.matcher("extend cup end table");
        while (mat.find())
            System.out.println("Match: " + mat.group());
    }
}
```
The output from the program is shown here:
> Match: extend  
> Match: end

As the output shows, the pattern **"e.+?d"** will match the shortest sequence that begins with e and ends with d. Thus, two matches are found.

***

