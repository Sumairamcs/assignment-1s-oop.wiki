



#local variable



variable define inside methods ,constructor or blocks are called local variables. The variable will b declared and initialize with




#Class variables: 

Class variables are variables declared with in a class, outside any method, with the static keyword.



#Types of Modifier



1 ACCESS Modifier

2 Non Access Modifier



#ACCESS MODIFIER IN JAVA
 

..private

..public

..protected


#PRIVATE ACCESS MODIFIER
.
Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself. Private access modifier is the most restrictive access level. Class and interfaces cannot be private. Variables that are declared private can be accessed outside the class if public getter methods are present in the class. Using the private modifier is the main way that an object encapsulates itself and hide data from the outside world.


#Public access Modifier


A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe. 



#Class.


 A class can have any number of methods to access the value of various kinds of methods. In the above example, barking(), hungry() and sleeping() are methods.



# getter and setter

the public setX() and getX() methods are the access point of the instance variable of the class. Normally, these are referred as getter and setter. Therefore any class that wants to access the variables should access them through these getter and setter.
