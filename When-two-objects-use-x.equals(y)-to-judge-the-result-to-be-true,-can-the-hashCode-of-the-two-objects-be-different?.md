In Java programming, equals() or == is often used to judge whether two objects are equal, but the difference and principle may not be completely clear to many people. Today, I will use the above question to see the difference and principle between equals() and ==.

1. Data types and the meaning of ==
Data types in Java are divided into basic data types and reference data types:

Primitive types: The smallest granular data types built into a programming language. It includes four categories and eight types

4 integer types: byte, short, int, long
2 floating point types: float, double
1 character type: char
1 boolean type: boolean
Reference type: A reference is also called a handle. A reference type is a data form defined in a programming language that stores the address value of the address where the actual content is located in the handle.

kind
interface
array
For primitive types, == compares their values
For reference types, == compares their address in memory (heap memory address)
example:

public void test(){
    int num1 = 100;
    int num2 = 100;

    String str1 = "James";
    String str2 = "James";

    String str3 = new String("James");
    String str4 = new String("James");

    System.out.println("num1 == num2 : " + (num1 == num2));
    System.out.println("str1 address : " + System.identityHashCode(str1) + ";\nstr2 address : " + System.identityHashCode(str1) + ";\nstr1 == str2 : " + (str1 == str2) );
    System.out.println("str3 address : " + System.identityHashCode(str3) + ";\nstr4 address : " + System.identityHashCode(str4) + ";\nstr3 == str4 : " + (str3 == str4) );
}
Running the above code yields the following results:

num1 == num2 : true

str1 address : 1174290147;
str2 address : 1174290147;
str1 == str2 : true

str3 address : 1289696681;
str4 address : 1285044316;
str3 == str4 : false
It can be seen that the memory addresses of str1 and str2 are both 1174290147, so using == is judged to be true, but the addresses of str3 and str4 are different, so it is judged to be false.

2. equals () method analysis
In the Java language, all classes inherit from the Object superclass, and there is also an equals() method in this class, so let's take a look at this method first.

public boolean equals(Object obj) {
    return (this == obj);
}
It can be seen that this method is very simple, which is to compare the memory address of the object. Therefore, when the object does not override this method, this method is used by default, that is, the memory address value of the object is compared. But classes like String, Integer, etc. have overridden equals(). Take String as an example below.

public boolean equals(Object anObject) {
        if (this == anObject) {
            return true;
        }
        if (anObject instanceof String) {
            String anotherString = (String)anObject;
            int n = length();
            if (n == anotherString.length()) {
                int i = 0;
                while (n-- != 0) {
                    if (charAt(i) != anotherString.charAt(i))
                            return false;
                    i++;
                }
                return true;
            }
        }
        return false;
    }
Obviously, String's equals() method just compares its data value, not the object's memory address.
Test it out with String as an example.

public void test() {

    String str1 = "James";
    String str2 = "James";

    String str3 = new String("James");
    String str4 = new String("James");

    System.out.println("str1 address : " + System.identityHashCode(str1) + ";\nstr2 address : " + System.identityHashCode(str1) + ";\nstr1.equals(str2) : " + str1.equals( str2));
    System.out.println("str3 address : " + System.identityHashCode(str3) + ";\nstr4 address : " + System.identityHashCode(str4) + ";\nstr3.equals(str4) : " + str3.equals( str4));
}
The result is:

str1 address : 1174290147;
str2 address : 1174290147;
str1.equals(str2) : true

str3 address : 1289696681;
str4 address : 1285044316;
str3.equals(str4) : true
It can be found that whether the memory address of the object is the same or not does not affect the result, so the String type compares the data value, not the memory address value.

So to summarize the difference between equals() and == :
    Primitive types: compare their values ​​for equality
    Reference types: compare their memory addresses for equality
equals()
    Basic Types: Using == to Compare
    Reference types: By default, their addresses are compared for equality; if the equals() method is overridden, they are compared according to the requirements of the override.
equals() and hashCode()
After a detailed understanding of the role and difference between == and equals (), let's study the previous question:
When two objects use x.equals (y) to judge the result to be true, can the hashCode of the two objects be different?
First we need to know what exactly hashCode is? Let's take a look at the superclass of Object.

public int hashCode() {
 return identityHashCode(this); // return the memory address value of the object here
}
The code is also very simple. It seems that by default, the hashCode is equal to the memory address value of the object (Note: The System.identityHashCode (Object obj) method is used to obtain the memory address of the object, which is used in the previous sample code). After being overridden like the equals () method, the hashCode () method can also be overridden, and the two generally appear in pairs.
Simply test what changes after the String type overrides the hashCode() method.

public void test() {
 String str1 = "James";
 System.out.println("str1 address : " + System.identityHashCode(str1) + "\nstr1 hashCode : " + str1.hashCode());
}
Summarize
So far, the difference and function of == and equals (), the relationship and use of equals () and hashCode have been clearly understood. Here's a summary:

For the difference between equals() and ==:
 Primitive types: compare their values ​​for equality
 Reference types: compare their memory addresses for equality
equals()

 Basic Types: Using == to Compare
 Reference types: By default, their addresses are compared for equality; if the equals() method is overridden, they are compared according to the requirements of the override
For the relationship between equals() and hashCode():
According to the documentation in the Object superclass, the equals() and hashCode() methods should go hand in hand. The above example is just to illustrate that there is such a situation, but that is not a very good application.

So be sure to remember that the equals () and hashCode () methods should go hand in hand.
So be sure to remember that the equals () and hashCode () methods should go hand in hand.
So be sure to remember that the equals () and hashCode () methods should go hand in hand.

———————————————
Original author: zhaozhangxiao
From the link: https://learnku.com/articles/59649
Copyright notice: The copyright belongs to the author. For commercial reprints, please contact the author for authorization. For non-commercial reprints, please keep the above author information and original link.
