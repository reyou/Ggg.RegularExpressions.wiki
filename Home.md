### Bookmarks

* https://regex101.com/   
* https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285

* * * 

### OR operator — | or []

![](https://i.imgur.com/mVVmgRB.png)

### Quantifiers — * + ? and {}

![](https://i.imgur.com/9sUY94G.png)

### Anchors — ^ and $

![](https://i.imgur.com/1A7Vmmk.png)

* * * 
 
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
### Working with Classes of Characters
```
// Use a character class.
import java.util.regex.*;
class RegExpr7 {
public static void main(String args[]) {
// Match lowercase words.
Pattern pat = Pattern.compile("[a-z]+");
Matcher mat = pat.matcher("this is a test.");
while(mat.find())
System.out.println("Match: " + mat.group());
}
}
```
> The output is shown here:  
> Match: this  
> Match: is  
> Match: a  
> Match: test  

***
### Using replaceAll( )
```
class RegExpr8 {
    public static void main(String args[]) {
        String str = "Jon Jonathan Frank Ken Todd";
        Pattern pat = Pattern.compile("Jon.*? ");
        Matcher mat = pat.matcher(str);
        System.out.println("Original sequence: " + str);
        str = mat.replaceAll("Eric ");
        System.out.println("Modified sequence: " + str);
    }
}
```
> The output is shown here:  
> Original sequence: Jon Jonathan Frank Ken Todd  
> Modified sequence: Eric Eric Frank Ken Todd  

Because **the regular expression "Jon.*? " matches any string that begins with Jon followed**
**by zero or more characters, ending in a space, it can be used to match and replace both**
**Jon and Jonathan with the name Eric**. Such a substitution is not easily accomplished
without pattern matching capabilities.

***
### Using split( )

For example, the following program finds tokens that are separated by spaces, commas, periods, and exclamation points:

```
class RegExpr9 {
    public static void main(String args[]) {
// Match lowercase words.
        Pattern pat = Pattern.compile("[ ,.!]");
        String strs[] = pat.split("one two,alpha9 12!done.");
        for (int i = 0; i < strs.length; i++) {
            System.out.println("Next token: " + strs[i]);
        }
    }
}
```
> The output is shown here:
> Next token: one  
> Next token: two  
> Next token: alpha9  
> Next token: 12  
> Next token: done  

***


