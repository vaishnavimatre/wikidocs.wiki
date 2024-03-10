# What is String Builder ?
* String Builder is a class in java api that provide mutable sequence of character .
* it is used for Dynamic Manipulation.

# What is String Buffer ?
* it contains sequence of character but the length and content of sequence can be changed through certain method calls. 

# When to use String Builder ?
*String requires more time for add,delete operation , so in that case String Builder is used.
*String builder require less time for modification.

ex:
Public class Demo{
StringBuilder sb= new StringBuilder("Tony");
System.out.println(sb.charAt(0));
}

# When to use String Buffer ?
*String Buffer is like a string , but can be modified and also length and content of the sequence can be changed through certain methods calls.

ex:
Public class Demo1{
* StringBuffer sb = new StringBuffer("Java");
System.out.println(sb.capacity());
}

# What are method available of String Builder and String Buffer ?
StringBuffer in Java provides similar functionality to StringBuilder but is synchronized, making it thread-safe. Here are some of the commonly used methods available in the StringBuffer and String Builder :
1. append():
StringBuffer sb = new StringBuffer();
sb.append("Hello");
sb.append(" World");

2.Insert():
StringBuffer sb = new StringBuffer("Hello");
sb.insert(5, " World");

3.indexOf():
StringBuilder sb = new StringBuilder("Hello World");
int index = sb.indexOf("World"); 

4.charAt():
StringBuilder sb = new StringBuilder("Hello World");
char ch = sb.charAt(6); 

5.length():
StringBuilder sb = new StringBuilder("Hello World");
int len = sb.length(); 

