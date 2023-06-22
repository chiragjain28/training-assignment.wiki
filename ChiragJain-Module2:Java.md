# Java Fundamentals

## Declarations and Access Controls
Creating a variable is also referred to as declaring a variable. To create a variable in Java, you must specify its data type and name.
```
int number = 25 // Integer type variable 
String str = "Chirag" // String type Variable
```
### Identifiers Declaration:
Identifiers in Java can begin with a letter, an underscore, or a currency character. Other types of naming are not allowed. They can be of any length. Only in the case of JavaBeans methods, they must be named using CamelCase.In Java, we have variables, methods, classes, packages, and interfaces as identifiers.

**Local Variables:**
The scope of local variables will be only within the given method or class. These variables should be initialized during declaration. Access modifiers cannot be applied to local variables.
```
public static void main(String[] args)
{    
  String helloMessage = “Hello, World!”;    
  System.out.println(helloMessage);
}
```
**Instance Variables:**
Instance variables are values that can be defined inside the class but outside the methods and begin to live when the class is defined.

Here, unlike local variables, we don’t need to assign initial values.
It can be defined as public, private, and protected.
It can be defined as a final.
It cannot be defined as abstract and static
```
class Page {  
public String pageName;  
// instance variable with public access  
private int pageNumber;  
}
```
### Access Modifiers

The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class. We can change the access level of fields, constructors, methods, and class by applying the access modifier on it.

There are four types of Java access modifiers:

Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.
Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

![image](https://user-images.githubusercontent.com/103531814/217228770-1dae79b6-238e-4e9f-98e2-90c117d6e633.png)

## Declare Classes
A class is a group of objects which have common properties. It is a template or blueprint from which objects are created. It is a logical entity. It can't be physical
A class in Java can contain:

Fields
Methods
Constructors
Blocks
Nested class and interface

You can declare a class by writing the name of the next to the class keyword, followed by the flower braces. Within these, you need to define the body (contents) of the class i.e. fields and methods.
To make the class accessible to all (classes) you need to make it public.
```
class Student
{ 
    int id;//data member (also instance variable) 
    String name; //data member (also instance variable) 
 
    public static void main(String args[])
    { 
        Student s1=new Student();//creating an object of Student 
        System.out.println(s1.id); 
        System.out.println(s1.name); 
     } 
}
```
## Declare Interfaces
An interface in Java is a blueprint of a class. It has static constants and abstract methods.
The interface in Java is a mechanism to achieve abstraction. There can be only abstract methods in the Java interface, not method body. It is used to achieve abstraction and multiple inheritance in Java.
In other words, you can say that interfaces can have abstract methods and variables. It cannot have a method body.
Java Interface also represents the IS-A relationship.
It cannot be instantiated just like the abstract class.
There are mainly three reasons to use interface. They are given below.

It is used to achieve abstraction.
By interface, we can support the functionality of multiple inheritance.
It can be used to achieve loose coupling.

**Interface Declaration**
An interface is declared by using the interface keyword. It provides total abstraction; means all the methods in an interface are declared with the empty body, and all the fields are public, static and final by default. A class that implements an interface must implement all the methods declared in the interface.
```
interface <interface_name>{  
    // declare constant fields  
    // declare methods that abstract   
    // by default.  
}  

```
Interface fields are public, static and final by default, and the methods are public and abstract.
![image](https://user-images.githubusercontent.com/103531814/217232651-fe132131-a630-47a5-ac89-c33890163027.png)

### Declare Class Members

* A class members are the variables and methods defined inside the class.
* Generally, there are two types of class members:
* * Data members
* * Member functions
```
public class Bicycle {
        
    private int cadence;  // instance Variable 
    private int gear;    
    private int speed;
    private int id;
    private static int numberOfBicycles = 0; // static Variable
        
    public Bicycle(int startCadence, int startSpeed, int startGear){  // Constructor 
        gear = startGear;
        cadence = startCadence;
        speed = startSpeed;
        id = ++numberOfBicycles;
    }

    // new method to return the ID instance variable
    public int getID() {  // Member function
        return id;
    }
}
```
When a number of objects are created from the same class blueprint, they each have their own distinct copies of instance variables. In the case of the Bicycle class, the instance variables are cadence, gear, and speed. Each Bicycle object has its own values for these variables, stored in different memory locations.
Sometimes, you want to have variables that are common to all objects. This is accomplished with the static modifier. Fields that have the static modifier in their declaration are called static fields or class variables. They are associated with the class, rather than with any object.

Static methods, which have the static modifier in their declarations, should be invoked with the class name, without the need for creating an instance of the class, as in

ClassName.methodName(args)

## Constructors, Deconstructors

**Constructors**
A constructor is a block of codes similar to the method. It is called when an instance of the class is created. At the time of calling the constructor, memory for the object is allocated in the memory. It is a special type of method which is used to initialize the object. Every time an object is created using the new() keyword, at least one constructor is called.

Need of Constructor
Think of a Box. If we talk about a box class then it will have some class variables (say length, breadth, and height). But when it comes to creating its object(i.e Box will now exist in the computer’s memory), then can a box be there with no value defined for its dimensions? The answer is No. 
So constructors are used to assign values to the class variables at the time of object creation, either explicitly done by the programmer or by Java itself (default constructor)
When Constructor is called? 
Each time an object is created using a new() keyword, at least one constructor (it could be the default constructor) is invoked to assign initial values to the data members of the same class. 
Rules for writing constructors are as follows:
The constructor(s) of a class must have the same name as the class name in which it resides.
A constructor in Java can not be abstract, final, static, or Synchronized.
Access modifiers can be used in constructor declaration to control its access i.e which other class can call the constructor.
Types of Constructors in Java
* No-argument constructor
* Parameterized Constructor
* Default Constructor

```
class Geek
{   
  // A Constructor
  Geek() {
  }
}
```

**Destructor**
In Java, when we create an object of the class it occupies some space in the memory (heap). If we do not delete these objects, it remains in the memory and occupies unnecessary space that is not upright from the aspect of programming. To resolve this problem, we use the destructor.
The destructor is the opposite of the constructor. The constructor is used to initialize objects while the destructor is used to delete or destroy the object that releases the resource occupied by the object.

## Initialization Blocks
Initialization Block
In order to perform any operations while assigning values to an instance data member, an initializer block is used. In simpler terms, the initializer block is used to declare/initialize the common part of various constructors of a class. It runs every time whenever the object is created. The initializer block contains the code that is always executed whenever an instance is created and it runs each time when an object of the class is created. As we know constructor's first statement is super() but it's second statement is initialization block itself. It is automatically placed into the constructor. eg.
```
class Human
{  
    int man ;
    Human()   //constructor
    {
      System.out.println("speed is "+age);
    }             
    {
       man =100;   //instance block
    }       
    public static void main(String args[])
    {  
       Human b1=new Human ();  
       Human b2=new Human();  
    }      
}  
```

## Array 
Java array is an object which contains elements of a similar data type. Additionally, The elements of an array are stored in a contiguous memory location. It is a data structure where we store similar elements. We can store only a fixed set of elements in a Java array.
Array in Java is index-based, the first element of the array is stored at the 0th index, 2nd element is stored on 1st index and so on.
Unlike C/C++, we can get the length of the array using the length member. In C/C++, we need to use the sizeof operator.
In Java, array is an object of a dynamically generated class. Java array inherits the Object class, and implements the Serializable as well as Cloneable interfaces. We can store primitive values or objects in an array in Java. Like C/C++, we can also create single dimensional or multidimensional arrays in Java.
```
int[] intArray = new int[20];
```

## Enum
An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables).
To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Note that they should be in uppercase letters:
```
enum Level {
  LOW,
  MEDIUM,
  HIGH
}

public class Main {
  public static void main(String[] args) {
    Level myVar = Level.MEDIUM;

    switch(myVar) {
      case LOW:
        System.out.println("Low level");
        break;
      case MEDIUM:
         System.out.println("Medium level");
        break;
      case HIGH:
        System.out.println("High level");
        break;
    }
  }
}
```

## Naming Conventions 
Classes and Interfaces
• The first letter of each internal word capitalized. Interfaces names should also be capitalized just like class names.
• Use whole words and must avoid acronyms and abbreviations.

Variables
Variable names should be short yet meaningful.  should not start with underscore _ or dollar sign $ characters, even though both are  Serializable 

Methods
Method name should be in Lower camel case, also known as dromedary case.
e.g. -
•	compareToIgnoreCase(String str)
•	copyValueOf(char[] data)
Final variables are written in uppercase.
Java reference type names-
The standard Java naming convention demands that all reference types be written in [PascalCase](https://www.theserverside.com/definition/Pascal-case), also known as upper camel case.
•	ServerErrorException
•	RuntimeType

# Object Oriented Programming 

## Encapsulation
Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule which is mixed of several medicines.
We can create a fully encapsulated class in Java by making all the data members of the class private. Now we can use setter and getter methods to set and get the data in it.
The Java Bean class is the example of a fully encapsulated class.
Advantage of Encapsulation in Java
By providing only a setter or getter method, you can make the class read-only or write-only
It is a way to achieve data hiding in Java 
```
/A Java class which is a fully encapsulated class.  
//It has a private data member and getter and setter methods.  
package com.javatpoint;  
public class Student
{  
  //private data member  
  private String name;  
  //getter method for name  
  public String getName(){  
     return name;  
  }  
  //setter method for name  
  public void setName(String name)
  {  
     this.name=name  
  }  
}  
```
## Inheritance
Inheritance in Java is a mechanism in which one object acquires all the properties and behaviors of a parent object. It is an important part of 
 OOPs (Object Oriented programming system).
The idea behind inheritance in Java is that you can create new classes that are built upon existing classes. When you inherit from an existing class, you can reuse methods and fields of the parent class. Moreover, you can add new methods and fields in your current class also.
Inheritance represents the IS-A relationship which is also known as a parent-child relationship.

```
class Employee
{  
 float salary=40000;  
}  
class Programmer extends Employee
{  
 int bonus=10000;  
 public static void main(String args[])
 {  
   Programmer p=new Programmer();  
   System.out.println("Programmer salary is:"+p.salary);  
   System.out.println("Bonus of Programmer is:"+p.bonus);  
 }  
} 
```
Programmer IS-A Employee.
**Types of inheritance in java**

On the basis of class, there can be three types of inheritance in java: single, multilevel and hierarchical.
In java programming, multiple and hybrid inheritance is supported through interface only. We will learn about interfaces later.

![image](https://user-images.githubusercontent.com/103531814/217254163-85064fcf-6640-4537-99bb-91abaadc15a3.png)
![image](https://user-images.githubusercontent.com/103531814/217254205-df045255-0176-4cfe-81fd-8227c89d2650.png)

## Polymorphism
Polymorphism in Java is a concept by which we can perform a single action in different ways. Polymorphism is derived from 2 Greek words: poly and morphs. The word "poly" means many and "morphs" means forms. So polymorphism means many forms.
There are two types of polymorphism in Java: compile-time polymorphism and runtime polymorphism. We can perform polymorphism in java by method overloading and method overriding.

## Overriding/Overloading
In Java, Polymorphism is mainly divided into two types:
Compile-time Polymorphism
This type of polymorphism is achieved by method overloading.
Method overloading is a feature that allows a class to have more than one method having the same name, if their argument lists are different.
These methods are said to be overloaded and differentiated by the compiler by the number of parameters in the list and their types.
```
class Addition{
  void add(int a, int b){
    System.out.println(a+b);
  }
  void add(int a, int b, int c){
    System.out.println(a+b+c);
  }
```
Runtime Polymorphism
This type of polymorphism is achieved by method overriding.
Method overriding is a feature that allows a subclass or child class to provide a specific implementation of a method that is already provided by one of its super-classes or parent classes.
```
class Student{
  void display(){
    System.out.println("I am a student1");
  }
}
class Person extends Student{
  void display(){
    System.out.println("I am a student2");
  }
}
```

## Operators

####InstanceOf
In Java, InstanceOf is operator that checks if the object is an instance of specified class.
It returns either true or false.
InstanceOf operator also works for ancestors of the class. syntax:
```
// class instanceof class
class Student {
    public static void main(String[] args) {
        Student s = new Student();
        String a = "Hello";
        System.out.println(s instanceof Student); //true
        System.out.println(a instanceof String); // true
    }
}
```
####Conditional Operator
Conditional Operator checks the condition and decides the result on the basis of both conditions.
It returns either true or false.
There are three types of Conditional Operator.
* Conditional AND :
  AND is applied between two boolean expression and returns true if both the condition are true.
  if(x<y && y<z) //consider x,y, and z are imaginary integer variable
* Conditional OR :
  OR also applied between two boolean expression and returns true if any of both the condition is true.
  if(x<y || y<z) //consider x,y, and z are imaginary integer variable
* Ternary Operator :
  Ternary Operator is works like if-else statement It takes three operands. and evaluate on the basis of the condition provided.
* boolean isTrue = (x<y) ? 10 : 20 // x and y are imaginary integer variable 

####Logical Operator
Logical Operator is used to perform logical operations on boolean expression and let us combine multiple conditional statements.
There are three types of Logical Operator.
* Logical AND :
AND is applied between two boolean expression and returns true if both the condition are true.
if(x<y && y<z) //consider x,y, and z are imaginary integer variable
* Logical OR :
OR also applied between two boolean expression and returns true if any of both the condition is true.
if(x<y || y<z) //consider x,y, and z are imaginary integer variable
* Logical NOT :
NOT is applied on a single boolean expression and returns true if the condition is false or vice-versa.
if(!(x<y)) //consider x and y are imaginary integer variable

#### Arithmetic Operator
![image](https://user-images.githubusercontent.com/103531814/218548464-602ec6db-9642-49bf-b7d8-dae1aa1f1cf9.png)


## Control Flow Statements
Java compiler executes the code from top to bottom. The statements in the code are executed according to the order in which they appear. However, Java provides statements that can be used to control the flow of Java code. Such statements are called control flow statements. It is one of the fundamental features of Java, which provides a smooth flow of program.

**For Loop**
In Java, for loop is similar to C and C++. It enables us to initialize the loop variable, check the condition, and increment/decrement in a single line of code. We use the for loop only when we exactly know the number of times, we want to execute the block of code.

```
for(initialization, condition, increment/decrement) {    
//block of statements    
}
```
**Enhanced For Loop**
Java provides an enhanced for loop to traverse the data structures like array or collection. In the for-each loop, we don't need to update the loop variable. The syntax to use the for-each loop in java is given below.

```
for(data_type var : array_name/collection_name){    
//statements    
}    
```

**While Loop**
The [while loop](https://www.javatpoint.com/java-while-loop) is also used to iterate over the number of statements multiple times. However, if we don't know the number of iterations in advance, it is recommended to use a while loop. Unlike for loop, the initialization and increment/decrement doesn't take place inside the loop statement in while loop.

```
while(condition){    
//looping statements    
}   
```
 
**Switch**
In Java, are similar to if-else-if statements. The switch statement contains multiple blocks of code called cases and a single case is executed based on the variable which is being switched. The switch statement is easier to use instead of if-else-if statements. It also enhances the readability of the program.
```
switch (expression){  
    case value1:  
        statement1;  
        break;  
    .  
    .  
    .  
    case valueN:  
        statement;  
        break;  
    default:  
        default statement;  
}  
```
**Do Loop**
The do-while loop checks the condition at the end of the loop after executing the loop statements. When the number of iteration is not known and we have to execute the loop at least once, we can use do-while loop.

```
do     
{    
//statements    
} while (condition); 
```
   
**Continue/Break**
As the name suggests, the break statement  is used to break the current flow of the program and transfer the control to the next statement outside a loop or switch statement. However, it breaks only the inner loop in the case of the nested loop.

```
for(int i = 0; i<= 10; i++) {  
    System.out.println(i);  
    if(i==6) {  
        break;  
}  
}  
```
Unlike break statement, the continue statement  doesn't break the loop, whereas, it skips the specific part of the loop and jumps to the next iteration of the loop immediately.

```
for (int j = i; j<=5; j++) {    
    if(j == 4) {  
        continue;  
    }  
    System.out.println(j);  
}  
```

**Labelled/Unlabelled Statements**
Yes. Java supports labeled statements. You can put a label before a for statement and use the break/continue controls to jump to that label.

```
public class Tester { public static void main(String args[]) {

  first:
     for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++){
           if(i == 1){
              continue first;
           }
           System.out.print(" [i = " + i + ", j = " + j + "] ");
        }
     }
     System.out.println();
 
  second:
     for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++){
           if(i == 1){
              break second;
           }
           System.out.print(" [i = " + i + ", j = " + j + "] ");
        }
     }
}
}
```
## Exceptions

Although the default exception handler provided by the Java run-time system is useful for debugging, you will usually want to handle an exception yourself. Doing so provides two benefits. First, it allows you to fix the error. Second, it prevents the program from automatically terminating. Most users would be confused (to say the least) if your program stopped running and printed a stack trace whenever an error occurred! Fortunately, it is quite easy to prevent this.

### Using Try-Catch and Try-with-Resource
To guard against and handle a run-time error, simply enclose the code that you want to monitor inside a try block. Immediately following the try block, include a catch clause that specifies the exception type that you wish to catch.

```
class Exc2 {
public static void main(String args[]) {
int d, a;
try { // monitor a block of code.
d = 0;
a = 42 / d;
System.out.println("This will not be printed.");
} catch (ArithmeticException e) { // catch divide-by-zero error
System.out.println("Division by zero.");
}
System.out.println("After catch statement.");
}
}
```
This program generates the following output:
Division by zero.
After catch statement.

The goal of most well-constructed catch clauses should be to resolve the exceptional condition and then continue on as if the error had never happened.
Throwable overrides the toString() method (defined by Object) so that it returns a string containing a description of the exception. You can display this description in a println( ) statement by simply passing the exception as an argument. For example, the catch block in the preceding program can be rewritten like this:
```
catch (ArithmeticException e) {
System.out.println("Exception: " + e);
a = 0; // set a to zero and continue
}
```
output :

Exception: java.lang.ArithmeticException: // by zero

In some cases, more than one exception could be raised by a single piece of code. To handle this type of situation, you can specify two or more catch clauses, each catching a different type of exception.

### throw
it is possible for your program to throw an exception explicitly, using the throw statement. The general form of throw is shown here:

```
throw ThrowableInstance;
```

Here, ThrowableInstance must be an object of type Throwable or a subclass of Throwable. Primitive types, such as int or char, as well as non-Throwable classes, such as String and Object, cannot be used as exceptions.

There are two ways you can obtain a Throwable object:
using a parameter in a catch clause.
or creating one with the new operator.

The flow of execution stops immediately after the throw statement; any subsequent statements are not executed. The nearest enclosing try block is inspected to see if it has a catch statement that matches the type of exception. If it does find a match, control is transferred to that statement. If not, then the next enclosing try statement is inspected, and so on. If no matching catch is found, then the default exception handler halts the program and prints the stack trace.

```
// Demonstrate throw.
class ThrowDemo {
static void demoproc() {
try {
throw new NullPointerException("demo");
} catch(NullPointerException e) {
System.out.println("Caught inside demoproc.");
throw e; // rethrow the exception
}
}
public static void main(String args[]) {
try {
demoproc();
} catch(NullPointerException e) {
System.out.println("Recaught: " + e);
}
}
}
```
output:

Caught inside demoproc.
Recaught: java.lang.NullPointerException: demo

The program also illustrates how to create one of Java’s standard exception objects. Pay close attention to this line:
```
throw new NullPointerException("demo");
```

### throws

If a method is capable of causing an exception that it does not handle, it must specify this behavior so that callers of the method can guard themselves against that exception. You do this by including a throws clause in the method’s declaration.
Athrows clause lists the types of exceptions that a method might throw. This is necessary for all exceptions, except those of type Error or RuntimeException, or any of their subclasses. All other exceptions that a method can throw must be declared in the throws clause. If they are not, a compile-time error will result. This is the general form of a method declaration that includes a throws clause:
```
type method-name(parameter-list) throws exception-list
{
// body of method
}
```

### Finally
When exceptions are thrown, execution in a method takes a rather abrupt, nonlinear path that alters the normal flow through the method. Depending upon how the method is coded, it is even possible for an exception to cause the method to return prematurely. This could be a problem in some methods. For example, if a method opens a file upon entry and closes it upon exit, then you will not want the code that closes the file to be bypassed by the exception-handling mechanism. The finally keyword is designed to address this contingency.

finally creates a block of code that will be executed after a try/catch block has completed and before the code following the try/catch block. The finally block will execute whether or not an exception is thrown. If an exception is thrown, the finally block will execute even if no catch statement matches the exception.
This can be useful for closing file handles and freeing up any other resources that might have been allocated at the beginning of a method with the intent of disposing of them before returning.
The finally clause is optional. However, each try statement requires at least one catch or a finally clause.
If the try statement executes normally, without error. then also the finally block is executed.

### Exception Hierarchy
The java.lang.Throwable class is the root class of the Java Exception hierarchy inherited by two subclasses: Exception and Error.

![image](https://github.com/chiragjain28/training-assignment/assets/103531814/67f40911-b761-4733-bdac-0a882c300502)


### Creating a custom Exception
Exception defines four constructors.

Exception()
Exception(String msg) The first form creates an exception that has no description. The second form lets you specify a description of the exception.
Although specifying a description when an exception is created is often useful, sometimes it is better to override toString( ). Here’s why: The version of toString( ) defined by Throwable (and inherited by Exception) first displays the name of the exception followed by a colon, which is then followed by your description.
The following example declares a new subclass of Exception and then uses that subclass to signal an error condition in a method. It overrides the toString( ) method, allowing a carefully tailored description of the exception to be displayed.
```
// This program creates a custom exception type.
class MyException extends Exception {
private int detail;
MyException(int a) {
detail = a;
}
public String toString() {
return "MyException[" + detail + "]";
}
}
class ExceptionDemo {
static void compute(int a) throws MyException {
System.out.println("Called compute(" + a + ")");
if(a > 10)
throw new MyException(a);
System.out.println("Normal exit");
}
public static void main(String args[]) {
try {
compute(1);
compute(20);
} catch (MyException e) {
System.out.println("Caught " + e);
}
}
}
```
Output :
```
Called compute(1)
Normal exit
Called compute(20)
Caught MyException[20]
```

### Chained Exceptions:
The chained exception feature allows you to associate another exception with an exception. This second exception describes the cause of the first exception. For example, imagine a situation in which a method throws an ArithmeticException because of an attempt to divide by zero. However, the actual cause of the problem was that an I/O error occurred, which caused the divisor to be set improperly.

To allow chained exceptions, two constructors and two methods were added to Throwable. The constructors are shown here:
Throwable(Throwable causeExc)
Throwable(String msg, Throwable causeExc)
The chained exception methods added to Throwable are getCause( ) and initCause( ).
These methods are shown in Table 10-3 and are repeated here for the sake of discussion.
Throwable getCause( ) Throwable initCause(Throwable causeExc)
The getCause( ) method returns the exception that underlies the current exception. If there is no underlying exception, null is returned. The initCause( ) method associates causeExc with the invoking exception and returns a reference to the exception.

## Strings

To create a String initialized by an array of characters, use the constructor shown here: String(char chars[ ])
The contents of the array are copied whenever you create a String object from an array. If you modify the contents of the array after you have created the string, the String will be unchanged.

### Special String Operations
These operations include the automatic creation of new String instances from string literals, concatenation of multiple String objects by use of the + operator, and the conversion of other data types to a string representation. There are explicit methods available to perform all of these functions, but Java does them automatically as a convenience for the programmer and to add clarity.

* String Concatenation: In general, Java does not allow operators to be applied to String objects. The one exception to this rule is the + operator, which concatenates two strings, producing a String object as the result.
* When Java converts data into its string representation during concatenation, it does so by calling one of the overloaded versions of the string conversion method valueOf( ) defined by String. valueOf() is overloaded for all the simple types and for type Object. For the simple types, valueOf() returns a string that contains the human-readable equivalent of the value with which it is called.

### Character Extraction
* charAt() : To extract a single character from a String, you can refer directly to an individual character via the charAt() method. It has this general form: char charAt(int where)
* getChars() : If you need to extract more than one character at a time, you can use the getChars( ) method. It has this general form:
  ```
  void getChars(int sourceStart, int sourceEnd, char target[ ], int targetStart)
  ```
* toCharArray( ) : If you want to convert all the characters in a String object into a character array, the easiest way is to call toCharArray( ). It returns an array of characters for the entire string. It has this general form:
```
char[ ] toCharArray( )
```

### String Comparison
To compare two strings for equality, use equals( ). It has this general form: boolean equals(Object str)
To perform a comparison that ignores case differences, call equalsIgnoreCase( ). When it compares two strings, it considers A-Z to be the same as a-z. It has this general form:
```
boolean equalsIgnoreCase(String str)
```

The regionMatches( ) method compares a specific region inside a string with another specific region in another string. There is an overloaded form that allows you to ignore case in such comparisons. Here are the general forms for these two methods:
```
boolean regionMatches(int startIndex, String str2, int str2StartIndex, int numChars)
boolean regionMatches(boolean ignoreCase, int startIndex, String str2, int str2StartIndex, int numChars)
```
For both versions, startIndex specifies the index at which the region begins within the invoking String object. The String being compared is specified by str2. The index at which the comparison will start within str2 is specified by str2StartIndex. The length of the substring being compared is passed in numChars. In the second version, if ignoreCase is true, the case of the characters is ignored. Otherwise, case is significant.

The startsWith() method determines whether a given String begins with a specified string. Conversely, endsWith() determines whether the String in question ends with a specified string. They have the following general forms:

```
boolean startsWith(String str)
boolean endsWith(String str)
```
int compareTo(String str) :- returns - Less than zero if the invoking string is less than str.
Greater than zero if the invoking string is greater than str.
Zero if the two strings are equal.
indexOf() Searches for the first occurrence of a character or substring.
lastIndexOf() Searches for the last occurrence of a character or substring.
substring() :- You can extract a substring using substring( ). It has two forms.
```
String substring(int startIndex)
String substring(int startIndex, int endIndex)
```

replace( ) : The replace( ) method has two forms. The first replaces all occurrences of one character in the invoking string with another character
String replace(char original, char replacement)
The second form of replace( ) replaces one character sequence with another. It has this general form:

```
String replace(CharSequence original, CharSequence replacement)
```

trim() : The trim( ) method returns a copy of the invoking string from which any leading and trailing whitespace has been removed.
To change char cases use String toLowerCase() and String toUpperCase()


### equals() Versus ==
It is important to understand that the equals() method and the == operator perform two different operations. As just explained, the equals() method compares the characters inside a String object. The == operator compares two object references to see whether they refer to the same instance.

### StringBuffer
StringBuffer is a peer class of String that provides much of the functionality of strings. As you know, String represents fixed-length, immutable character sequences. In contrast, StringBuffer represents growable and writeable character sequences. StringBuffer may have characters and substrings inserted in the middle or appended to the end. StringBuffer will automatically grow to make room for such additions and often has more characters preallocated than are actually needed, to allow room for growth. Java uses both classes heavily, but many programmers deal only with String and let Java manipulate StringBuffers behind the scenes by using the overloaded + operator.
StringBuffer defines these four constructors:

StringBuffer( )
StringBuffer(int size)
StringBuffer(String str)
StringBuffer(CharSequence chars)

length() vs capacity()
```
//StringBuffer length vs. capacity.
class StringBufferDemo {
public static void main(String args[]) {
StringBuffer sb = new StringBuffer("Hello");
System.out.println("buffer = " + sb);
System.out.println("length = " + sb.length());
System.out.println("capacity = " + sb.capacity());
}
}
```
Here is the output of this program, which shows how StringBuffer reserves extra space for additional manipulations:

```
buffer = Hello
length = 5
capacity = 21
```

Since sb is initialized with the string “Hello” when it is created, its length is 5. Its capacity is 21 because room for 16 additional characters is automatically added.

To set the length of the buffer within a StringBuffer object, use setLength( ). Its general form is void setLength(int len)
The value of a single character can be obtained from a StringBuffer via the charAt( ) method. You can set the value of a character within a StringBuffer using setCharAt( ). Their general forms are shown here:
```
char charAt(int where)
void setCharAt(int where, char ch)
```

The append( ) method concatenates the string representation of any other type of data to the end of the invoking StringBuffer object. It has several overloaded versions. Here are a few of its forms:
```
StringBuffer append(String str)
StringBuffer append(int num)
StringBuffer append(Object obj)
```
Here, index specifies the index at which point the string will be inserted into the invoking StringBuffer object.

```
The following sample program inserts “like” between “I” and “Java”:
// Demonstrate insert().
class insertDemo {
public static void main(String args[]) {
StringBuffer sb = new StringBuffer("I Java!");
sb.insert(2, "like ");
System.out.println(sb);
}
}
```

reverse() : You can reverse the characters within a StringBuffer object using reverse( ), shown here: StringBuffer reverse()
### StringBuilder
It is identical to StringBuffer except for one important difference: it is not synchronized, which means that it is not thread-safe. The advantage of StringBuilder is faster performance. However, in cases in which you are using multithreading, you must use StringBuffer rather than StringBuilder.
contructores :-

* StringBuilder(): Constructs a string builder with no characters in it and an initial capacity of 16 characters.
* StringBuilder(int capacity): Constructs a string builder with no characters in it and an initial capacity specified by the capacity argument.
* StringBuilder(CharSequence seq): Constructs a string builder that contains the same characters as the specified CharSequence.
* StringBuilder(String str): Constructs a string builder initialized to the contents of the specified string.

## Dates
Date in Java
The Date class in Java is used to represent a specific instant in time, with millisecond precision.
The Date class is a part of the java.util package.
```
import java.util.Date;
 class Main{
    public static void main(String[] args){}
        Date d = new Date();
        System.out.println(d); // Wed Jan 25 11:28:32 IST 2023
    }
} 
```
The Java Date class is now deprecated. It is recommended to use the Calendar class instead.

There are different constructors available in the Date class to create a date object.
```
Date d = new Date(); // creates a date object with the current date and time
Date d = new Date(1000000000000L); // creates a date object with the specified milliseconds
Date d = new Date("Jan 25, 2023"); // creates a date object with the specified date
Date d = new Date(2023, 2, 25); // creates a date object with the specified year, month, and day)
Date d = new Date(2023, 0, 25, 11, 28, 32); // creates a date object with the specified year, month, day, hour, minute, and second
```
There are different methods available in the Date class to perform operations on dates.
```
d.getTime(); // returns the number of milliseconds since January 1, 1970, 00:00:00 GMT represented by this date
d.after(d1); // checks if this date is after the specified date
d.before(d1); // checks if this date is before the specified date
d.compareTo(d1); // compares two dates
d.equals(d1); // checks if two dates are equal
d.getDate(); // returns the day of the month represented by this date
d.getDay(); // returns the day of the week represented by this date
d.getYear(); // returns the year represented by this date.
// .
// .
// .
// .
// For Methods : 
// https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/util/Date.html

```
Timezones in Java
The TimeZone class in Java is used to get the time zone offset, time zone ID, and time zone name.
The TimeZone class is a part of the java.util package.
There are different constructors available in the TimeZone class to create a TimeZone object.

```
import java.util.TimeZone;
class Main{
    public static void main(String[] args){
        TimeZone tz = TimeZone.getTimeZone("Asia/Kolkata");
        System.out.println(tz.getDisplayName()); // India Standard Time
        System.out.println(tz.getID()); // Asia/Kolkata
        System.out.println(tz.getRawOffset()); // 19800000
        TimeZone tz1 = TimeZone.getTimeZone("Asia/Singapore");
        syso(tz1.getDisplayName()); // Singapore Standard Timeout
    }
}
```
Date Parsing and Conversion
The SimpleDateFormat class in Java is used to format and parse dates in a locale-sensitive manner.
The SimpleDateFormat class is a part of the java.text package.
There are different constructors available in the SimpleDateFormat class to create a SimpleDateFormat object.
```
import java.text.SimpleDateFormat;
class Main{
    public static void main(String[] args){
        SimpleDateFormat formatter = new SimpleDateFormat("dd/MM/yyyy");
        Date date = new Date();
        System.out.println(formatter.format(date)); // 25/01/2023
        SimpleDateFormat formatter1 = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");
        Date date1 = new Date();
        System.out.println(formatter1.format(date1)); // 25/01/2023 11:28:32
    }
}
```
There are different java pattterns and symbols available in the SimpleDateFormat class. 
![image](https://user-images.githubusercontent.com/103531814/218555261-f583e4a4-7b88-42d2-ac0b-7739fc4b5865.png)

## Wrapper Classes

### Using Wrapper Classes.
The wrapper class in Java provides the mechanism to convert primitive into object and object into primitive.

Since J2SE 5.0, autoboxing and unboxing feature convert primitives into objects and objects into primitives automatically. The automatic conversion of primitive into an object is known as autoboxing and vice-versa unboxing.'

Java is an object-oriented programming language, so we need to deal with objects many times like in Collections, Serialization, Synchronization, etc. Let us see the different scenarios, where we need to use the wrapper classes.

Change the value in Method: Java supports only call by value. So, if we pass a primitive value, it will not change the original value. But, if we convert the primitive value in an object, it will change the original value.
Serialization: We need to convert the objects into streams to perform the serialization. If we have a primitive value, we can convert it in objects through the wrapper classes.
Synchronization: Java synchronization works with objects in Multithreading. java.util package: The java.util package provides the utility classes to deal with objects.
Collection Framework: Java collection framework works with objects only. All classes of the collection framework (ArrayList, LinkedList, Vector, HashSet, LinkedHashSet, TreeSet, PriorityQueue, ArrayDeque, etc.) deal with objects only.

Primitive Type	Wrapper class
boolean	Boolean
char	Character
byte	Byte
short	Short
int	Integer
long	Long
float	Float
double	Double

### Autoboxing
The automatic conversion of primitive data type into its corresponding wrapper class is known as autoboxing, for example, byte to Byte, char to Character, int to Integer, long to Long, float to Float, boolean to Boolean, double to Double, and short to Short.

Since Java 5, we do not need to use the valueOf() method of wrapper classes to convert the primitive into objects.
```
int a=20;  
Integer i=Integer.valueOf(a);//converting int into Integer explicitly  
Integer j=a;//autoboxing, now compiler will write Integer.valueOf(a) internally 
```

### Unboxing

The automatic conversion of wrapper type into its corresponding primitive type is known as unboxing. It is the reverse process of autoboxing. Since Java 5, we do not need to use the intValue() method of wrapper classes to convert the wrapper type into primitives.

```
Integer a=new Integer(3);    
int i=a.intValue();//converting Integer to int explicitly  
int j=a;//unboxing, now compiler will write a.intValue() internally
```
 
## Garbage Collection

Garbage collection in Java is the process by which Java programs perform automatic memory management. 
Java programs compile to bytecode that can be run on a Java Virtual Machine, or JVM for short. When Java programs run on the JVM, objects are created on the heap, which is a portion of memory dedicated to the program. Eventually, some objects will no longer be needed. The garbage collector finds these unused objects and deletes them to free up memory.

in-use object, or a referenced object, means that some part of your program still maintains a pointer to that object. An unused or unreferenced object is no longer referenced by any part of your program. So the memory used by an unreferenced object can be reclaimed.

The programmer need not care for all those objects which are no longer in use. Garbage collector destroys these objects. The main objective of Garbage Collector is to free heap memory by destroying unreachable objects.
Just before destroying an object, Garbage Collector calls finalize() method on the object to perform cleanup activities.
Once finalize() method completes, Garbage Collector destroys that object. finalize() method is present in Object class with the following prototype.
```
protected void finalize() throws Throwable
```
The finalize() method is called by Garbage Collector, not JVM. However, Garbage Collector is one of the modules of JVM.
Object class finalize() method has an empty implementation. Thus, it is recommended to override the finalize() method to dispose of system resources or perform other cleanups.

## Collections and Generics

**Collection and Generics**
The Collection in Java is a framework that provides an architecture to store and manipulate the group of objects.

Java Collections can achieve all the operations that you perform on a data such as searching, sorting, insertion, manipulation, and deletion.

_**HashCode and Equals methods.**_

**HashCode**

The hashCode() method is defined in Java Object class which computes the hash values of given input objects. It returns an integer whose value represents the hash value of the input object.
The hashCode() method is used to generate the hash values of objects. Using these hash values, these objects are stored in Java collections such as HashMap, HashSet and HashTable.
The Integer class in Java contains two methods - hashCode() and hashCode(int value) which compute the hash values of Integer objects and primitive int values respectively.

**Equals**

The Java String class equals() method compares the two given strings based on the content of the string. If any character is not matched, it returns false. If all characters are matched, it returns true.
The equals() method is defined in the Java Object class. The String equals() method overrides the equals() method of the Object class.

Collections classes.
The Collection in Java is a framework that provides an architecture to store and manipulate the group of objects.
Java Collections can achieve all the operations that you perform on a data such as searching, sorting, insertion, manipulation, and deletion.
The java.util package contains all the classes and interfaces for the Collection framework. There are different Methods are used in the Collection framework. 
* add() method is used to insert the specified element into the specified collection.
* addAll() method is used to insert the specified collection into the specified collection.
* remove() method is used to remove the specified element from the specified collection.
* removeAll() method is used to remove the specified collection from the specified collection.
* retainAll() method is used to retain the specified collection from the specified collection.
* clear() method is used to remove all the elements from the specified collection.
* contains() method is used to check whether the specified element is present in the specified collection or not.
* containsAll() method is used to check whether the specified collection is present in the specified collection or not.
* isEmpty() method is used to check whether the specified collection is empty or not.
* size() method is used to return the number of elements in the specified collection.
* toArray() method is used to return an array containing all the elements of the specified collection.
* iterator() method is used to return an iterator over the elements of the specified collection.
* listIterator() method is used to return a list iterator over the elements of the specified collection.
* spliterator() method is used to create a late-binding and fail-fast Spliterator over the elements in the specified collection.
* forEach() method is used to perform the given action for each element of the Iterable until all elements have been processed or the action throws an exception.
* removeIf() method is used to remove all of the elements of this collection that satisfy the given predicate.
* stream() method is used to return a sequential Stream with this collection as its source.
* parallelStream() method is used to return a possibly parallel Stream with this collection as its source.
* toArray() method is used to return an array containing all the elements of this collection.
* toArray() method is used to return an array containing all the elements of this collection; the runtime type of the returned array is that of the specified array. and many more methods are there in the Collection framework.

_**Comparator and Comparable interfaces.**_

**Comparable**

Comparable provides a single sorting sequence. In other words, we can sort the collection on the basis of a single element such as id, name, and price.
The Comparable interface is found in the java.lang package and is used to order the objects of its own class. This interface contains only one method named compareTo(Object obj).
Comparable affects the original class, i.e., the actual class is modified.
```
import java.util.*;
class Student implements Comparable<Student>{
    int rollno;
    String name;
    int age;
    Student(int rollno,String name,int age){
        this.rollno=rollno;
        this.name=name;
        this.age=age;
    }
    public int compareTo(Student st){
        if(age==st.age)
            return 0;
        else if(age>st.age)
            return 1;
        else
            return -1;
    }
}
```

**Comparator**

The Comparator provides multiple sorting sequences. In other words, we can sort the collection on the basis of multiple elements such as id, name, and price etc.
Comparator doesn't affect the original class, i.e., the actual class is not modified.
A Comparator is present in the java.util package. It is used to compare two objects. It provides two compare() methods to compare two objects.
```
import java.util.*;
class Student{
    int rollno;
    String name;
    int age;
    Student(int rollno,String name,int age){
        this.rollno=rollno;
        this.name=name;
        this.age=age;
    }
}
class AgeComparator implements Comparator<Student>{
    public int compare(Student s1,Student s2){
        if(s1.age==s2.age)
            return 0;
        else if(s1.age>s2.age)
            return 1;
        else
            return -1;
    }
}
class NameComparator implements Comparator<Student>{
    public int compare(Student s1,Student s2){
        return s1.name.compareTo(s2.name);
    }
}
```
**Collections Sorting**
Java Collections class provides us with a very convenient method Collections.sort() to sort all List implementations such as LinkedList and ArrayList. There are two overloaded Collections.sort() methods, which are:

sort(List list): Sorts the elements of the List in ascending order of their natural ordering.

sort(List list, Comparator c) : Sorts the elements of the list according to the order induced by the comparator.
```
import java.util.*;
class Fruit{
    String name, taste;
    int size;
    Fruit(String name, String taste, int size){
        this.name = name;
        this.taste = taste;
        this.size = size;
    }
    public static void main(String args[]){
        ArrayList<Fruit> al = new ArrayList<Fruit>();
        al.add(new Fruit("Apple","Sweet",100));
        al.add(new Fruit("Orange","Sour",80));
        al.add(new Fruit("Banana","Sweet",120));
        Collections.sort(al, new FruitComparator());
        for(Fruit f:al){
            System.out.println(f.name+" "+f.taste+" "+f.size);
        }
    }
    public static class FruitComparator implements Comparator<Fruit>{
        public int compare(Fruit f1, Fruit f2){
            return f1.size - f2.size;
        }
    }
}
```
### Generics
Generics means parameterized types. The idea is to allow type (Integer, String, … etc., and user-defined types) to be a parameter to methods, classes, and interfaces. Using Generics, it is possible to create classes that work with different data types. An entity such as class, interface, or method that operates on a parameterized type is a generic entity.

```
public class Test<T> {
    // An object of type T is declared
    T obj;
    Test(T obj) {  this.obj = obj;  }  // constructor
    public T getObject()  { return this.obj; }
}
```

## File IO

Java brings various Streams with I/O package that helps the user to perform all the input-output operations. These streams support all the types of objects, data-types, characters, files etc to fully execute the I/O operations.

**Understanding of various File related classes**
The java.io package contains nearly every class to perform input and output (I/O) in Java. All these streams represent an input source and an output destination. The stream in the java.io package supports many data such as primitives, object, localized characters, etc.

Java FileWriter and FileReader classes are used to write and read data from text files. It is recommended not to use the FileInputStream and FileOutputStream classes if you have to read and write any textual information as these are Byte stream classes.

### File Class

The File class is an abstract representation of file and directory pathname. A pathname can be either absolute or relative.

The File class have several methods for working with directories and files such as creating new directories or files, deleting and renaming directories or files, listing the contents of a directory etc.

### File Writer

Java FileWriter class of java.io package is used to write data in character form to file. Java FileWriter class is used to write character-oriented data to a file. It is a character-oriented class that is used for file handling in java.

This class inherits from OutputStreamWriter class which in turn inherits from the Writer class.

**Constructor**

* FileWriter(File file) – Constructs a FileWriter object given a File object.
* FileWriter (File file, boolean append) – constructs a FileWriter object given a File object.

**Methods**

* public void write (int c) throws IOException – Writes a single character.
* public void write (char [] stir) throws IOException – Writes an array of characters.
* public void write(String str)throws IOException – Writes a string.
* public void flush() throws IOException - flushes the stream
* public void close() throws IOException - flushes the stream first and then closes the writer. 

### File Reader

Java FileReader class is used to read data from the file. It returns data in byte format like FileInputStream class.

It is character-oriented class which is used for file handling in java.

**Constructor**

* FileReader(File file) – Creates a FileReader , given the File to read from
* FileReader(String fileName) – Creates a new FileReader , given the name of the file to read from 

**Methods**

* public int read () throws IOException – Reads a single character. This method will block until a character is available, an I/O error occurs, or the end of the stream is reached.

* public void close() throws IOException - closes the reader.

* public long skip(long n) throws IOException – Skips characters. This method will block until some characters are available, an I/O error occurs, or the end of the stream is reached.

**Read/Write Files**
Reading and writing files in Java is done using the File class. The File class is used to create, delete, rename, and find files and directories.

**Writing to a file**
```
import java.io.File;
import java.io.IOException;
public class FileDemo {
   public static void main(String[] args) {
      try {
         FileWriter writer = new FileWriter("file.txt", true);
            writer.write("Hello World");
            writer.close();
      } catch (IOException e) {
         e.printStackTrace();
      }
   }
}
```
**Reading from a file**
```
import java.io.File;
public class FileDemo {
   public static void main(String[] args) {
      try{
            FileReader reader = new FileReader("file.txt");
            int character;
            while ((character = reader.read()) != -1) {
               System.out.print((char) character);
            }
            reader.close();

      } catch(Exception e){
            e.printStackTrace();
      }
    }
}
```
**Various IO Stream Classes and their usages**

* InputStream – This is the base class for all input streams. It defines the basic methods for reading bytes from a stream.
* OutputStream – This is the base class for all output streams. It defines the basic methods for writing bytes to a stream.
* Reader – This is the base class for all readers. It defines the basic methods for reading characters from a stream.
* Writer – This is the base class for all writers. It defines the basic methods for writing characters to a stream.
* FileInputStream – This class is used to read data from a file in byte form.
* FileOutputStream – This class is used to write data to a file in byte form.
* FileReader – This class is used to read data from a file in character form.
* FileWriter – This class is used to write data to a file in character form.
* BufferedInputStream – This class is used to read data from a stream in a buffered manner.
* BufferedOutputStream – This class is used to write data to a stream in a buffered manner.
* BufferedReader – This class is used to read data from a stream in a buffered manner.
* BufferedWriter – This class is used to write data to a stream in a buffered manner.
* DataInputStream – This class is used to read primitive data types from a stream.
* DataOutputStream – This class is used to write primitive data types to a stream.
* PrintStream – This class is used to write formatted data to a stream.
* PrintWriter – This class is used to write formatted data to a stream.
* ByteArrayInputStream – This class is used to read data from a byte array.
* ByteArrayOutputStream – This class is used to write data to a byte array.
* CharArrayReader – This class is used to read data from a character array.
* CharArrayWriter – This class is used to write data to a character array.

**Class Hierarchy of various File IO classes.**

**InputStream** - Java application uses an input stream to read data from a source; it may be a file, an array, peripheral device or socket. InputStream
class is an abstract class. It is the superclass of all classes representing an input stream of bytes.
 
![image](https://user-images.githubusercontent.com/103531814/218637206-99cb8fde-df0d-48ce-a3c2-0e869cc361bc.png)

**OutputStream** - Java application uses an output stream to write data to a destination; it may be a file, an array, peripheral device or socket. OutputStream class is an abstract class. It is the superclass of all classes representing an output stream of bytes.

## Java Stream API
* when you want to work with lot of data and want to use multiple threads, Its always better to have immutable data.
* in java 8, we got a concept called stream.
* we got stream() as well as parallelStream().
* When we got huge amount of data and you want to do the processing using multiple threads, you can use parallelStream() and the beauty is that you don't have to create parallel threads, java will handle that for you.
* stream() method will returan you a stream object.
* Once we consume the stream we can not use it again. (i.e. we can't use it again).
* You can use the map() method of Stream class to perform the operation on data. operation like double the value, Subtract the value etc.

Example to double the value using Stream.
```
List<Integer> nums=Arrays.asList(54,6,35,24,3);
Stream<Integer> data=nums.stream().map(n -> 2*n);
data.forEach(n -> System.out.println(n));
```

if you want to perform above operation to only odd number then use filter()->
```
Stream<Integer> data=nums.stream().filter(n -> n/2==1).map(n -> 2*n).forEach(n -> System.out.println(n));
```
the filter in above line takes an object of pridicate (i.e. it return boolean value in filter).
What if we don't want to use the lamda function in this filter() method then we can create an object of Predicate ->
```
Predicate<Integer> predi=new Predicate<Integer>(){
@Overide
public boolean test(Integer n){
return (n%2==1);
}
}
Stream<Integer> data=nums.stream().filter(predi).map(n -> 2*n).forEach(n -> System.out.println(n));
```

if you want to sort it also, then ->
```
Stream<Integer> data=nums.stream().sorted().filter(n -> n/2==1).map(n -> 2*n).forEach(n -> System.out.println(n));
Now instead of printing we want ot add all the values we can use reduce() method.
int sum=nums.stream().filter(predi).map(n -> 2*n).reduce(0, (c,e) -> c+e);
```

Sometimes your values are dependent upon previous or earlier opertation in that case don't use parallelStream.

### Lambda Expressions:
Java 8 introduced Lambda Expressions as a concise way of representing functional interfaces.
A lambda expression is an anonymous function that can be treated as an object.
They are used to pass behavior as a method argument.
```
// Define a functional interface
interface MathOperation {
  int operation(int a, int b);
}

// Define a lambda expression and assign it to a variable of the functional interface type
MathOperation add = (a, b) -> a + b;

// Use the lambda expression
int result = add.operation(3, 4);
System.out.println("Result: " + result); // Output: Result: 7
```

### Functional Interfaces:
A functional interface is an interface that has only one abstract method.
Java 8 comes with several functional interfaces, like Predicate, Function, Consumer, etc.
A lambda expression can be used to provide the implementation of the abstract method of a functional interface.
```
// Define a functional interface
interface MyFunctionalInterface {
  void process();
}

// Use the functional interface
MyFunctionalInterface process = () -> System.out.println("Processing");
process.process(); // Output: Processing
```

### Supplier, Consumer and BiConsumer:
Supplier is a functional interface that represents a function that returns a value without taking any argument.
```
// Use the Supplier functional interface
Supplier<String> supplier = () -> "Supplier result";
System.out.println(supplier.get()); // Output: Supplier result
```
Consumer is a functional interface that represents a function that takes a single argument but doesn't return any value.
```
// Use the Consumer functional interface
Consumer<String> consumer = (s) -> System.out.println("Consuming: " + s);
consumer.accept("Consumer input"); // Output: Consuming: Consumer input
```

BiConsumer is a functional interface that represents a function that takes two arguments but doesn't return any value.
```
// Use the BiConsumer functional interface
BiConsumer<String, String> biConsumer = (s1, s2) -> System.out.println("Consuming: " + s1 + " and " + s2);
biConsumer.accept("BiConsumer input 1", "BiConsumer input 2"); // Output: Consuming: BiConsumer input 1 and BiConsumer input 2
```

### Predicate and BiPredicate:
Predicate is a functional interface that represents a function that takes one argument and returns a boolean value.
It has a method called test() and this test returns true or false.
```
// Use the Predicate functional interface
Predicate<Integer> isEven = (i) -> i % 2 == 0;
System.out.println(isEven.test(4)); // Output: true
```

BiPredicate is a functional interface that represents a function that takes two arguments and returns a boolean value.
```
// Use the BiPredicate functional interface
BiPredicate<Integer, Integer> isGreater = (i1, i2) -> i1 > i2;
System.out.println(isGreater.test(4, 2)); //
```
### Function and BiFunction:
Function is a functional interface that represents a function that takes one argument and returns a value.
```
// Use the Function functional interface
Function<Integer, String> intToString = (i) -> Integer.toString(i);
System.out.println(intToString.apply(123)); // Output: 123
```
BiFunction is a functional interface that represents a function that takes two arguments and returns a
```
// Use the BiFunction functional interface
BiFunction<Integer, Integer, String> sumToString = (i1, i2) -> Integer.toString(i1 + i2);
System.out.println(sumToString.apply(2, 3)); // Output: 5
```
### UnaryOperator and BinaryOperator
BinaryOperator is a special type of functional interface that extends the BiFunction interface and operates on two values of the same type.
```
// Use the BinaryOperator functional interface
BinaryOperator<Integer> max = (i1, i2) -> Math.max(i1, i2);
System.out.println(max.apply(5, 3)); // Output: 5
```
### Using Java Streams with Collections:
Java Streams provide a way to process data in a functional way, including processing collections.
```
// Create a list of integers
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Use the stream API to filter and map the elements in the list
List<Integer> filteredAndSquared = numbers.stream()
.filter(n -> n % 2 == 0)
.map(n -> n * n)
.collect(Collectors.toList());

System.out.println(filteredAndSquared); // Output: [4, 16]
```

## Serialization

### ObjectOutputStream and ObjectInputStream.
The ObjectOuputStream class of java.io package can be used to write objects that can be read by ObjectInputStream.

They are used to serialize objects. Serialization is the process of converting an object into a stream of bytes. The stream of bytes can be saved to a file or sent over a network. The stream of bytes can be converted back into an object. This process is called deserialization.
```
import java.io.*;
FileOutputStream fos = new FileOutputStream("temp.out");
ObjectOutputStream oos = new ObjectOutputStream(fos);
oos.writeObject(new Integer(42));
oos.close();
import java.io.*;
FileInputStream fis = new FileInputStream("temp.out");
ObjectInputStream ois = new ObjectInputStream(fis);
Integer i = (Integer) ois.readObject();
ois.close();
```
### Object Graphs
An object graph contains a set of objects that are automatically serialized given that the object that contains the reference is serialized too. Any object that is serialized and contains an object reference, the object reference will be serialized by the JVM.
```
import java.io.*;
class A implements Serializable {
    B b;
}
class B implements Serializable {
    C a;
}
class C implements Serializable {
    int i = 10;
}
public class Main {
    public static void main(String[] args) throws Exception {
        A a = new A();
        FileOutputStream fos = new FileOutputStream("temp.out");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(a);
        oos.close();

        FileInputStream fis = new FileInputStream("temp.out");
        ObjectInputStream ois = new ObjectInputStream(fis);
        A a2 = (A) ois.readObject();
        ois.close();
        // Output : a2.b.a.i = 10
    }
}
```

### Using writeObject and readObject
Java classes which require user defined handling of serialization and deserialization, they need to use readObject and writeObject methods.
The writeObject method writes the byte stream in physical location.
The readObject method is used to read byte stream from physical location and type cast to required class.
```
import java.io.*;
class A implements Serializable {
    B b;
    private void writeObject(ObjectOutputStream oos) throws Exception {
        oos.defaultWriteObject();
        oos.writeInt(b.i);
    }
    private void readObject(ObjectInputStream ois) throws Exception {
        ois.defaultReadObject();
        b = new B(ois.readInt());
    }
}
class B implements Serializable {
    int i;
    B(int i) {
        this.i = i;
    }
}
public class Main {
    public static void main(String[] args) throws Exception {
        A a = new A();
        a.b = new B(10);
        FileOutputStream fos = new FileOutputStream("temp.out");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(a);
        oos.close();

        FileInputStream fis = new FileInputStream("temp.out");
        ObjectInputStream ois = new ObjectInputStream(fis);
        A a2 = (A) ois.readObject();
        ois.close();
        // Output : a2.b.i = 10
    }
}
```
## Inner Classes
Java inner class or nested class is a class that is declared inside the class or interface. We use inner classes to logically group classes and interfaces in one place to be more readable and maintainable.Private methods of the outer class can be accessed, so bringing a new dimension and making it closer to the real world.

**Types of Inner Classes**
There are four types of inner classes in Java:

### Member Inner Class
A member inner class is a class that is defined within another class. It is a non-static class. It can access all the members of the outer class including private data members and methods. It can also be accessed by any other class within the package. It cannot access local variables of a method unless they are declared final.
```
public class OuterClass {  
    private int data = 30;  
    class InnerClass{  
        void msg(){System.out.println("data is "+data);}  
    }  
    public static void main(String args[]){  
        OuterClass obj = new OuterClass();  
        OuterClass.InnerClass in = obj.new InnerClass();  
        in.msg();  
    }  
}  
```
### Local Inner Class
A local inner class is a class that is defined within a method. It is a non-static class. It cannot access any non-final local variables of the enclosing method. It can access all the members of the enclosing class. It cannot be accessed from outside the method.
```
public class OuterClass{  
    private int data=30;  
    void display(){  
        class Local{  
            void msg(){System.out.println(data);}  
        }  
        Local l=new Local();  
        l.msg();  
    }  
    public static void main(String args[]){  
        OuterClass obj=new OuterClass();  
        obj.display();  
    }  
}
```
### Anonymous Inner Class
An anonymous inner class is a class that has no name. It is created for implementing interfaces and extending classes but has no use after creating an object of it. It is created using new keyword. It can be created only inside a method and cannot be declared inside a class or interface. It cannot have a constructor. It can access all the members of the enclosing class including private data members and methods. It cannot access local variables of a method unless they are declared final.
```
interface Message{  
    void msg();  
}
public class TestAnonymousInner{  
    public static void main(String args[]){  
        Message m = new Message(){  
            public void msg(){
                System.out.println("Hello anonymous inner class");
            }  
        };  
        m.msg();  
    }  
}
```
### Static Nested Class
A static nested class is a class that is defined within another class with the static keyword. It cannot access non-static data members and methods. It can be accessed using the outer class name. It cannot access non-static (instance) data members or methods. It can access static data members of outer class including private. It can be accessed by other classes by outer class name. It cannot access non-static (instance) data members or methods. It can access static data members of outer class including private. It can be accessed by other classes by outer class name.

```
class OuterClass{  
    static int data=30;  
    static class Inner{  
        void msg(){System.out.println("data is "+data);}  
    }  
    public static void main(String args[]){  
        OuterClass.Inner obj=new OuterClass.Inner();  
        obj.msg();  
    }  
}
```
## Threads

The Java run-time system depends on threads for many things, and all the class libraries are designed with multithreading in mind. In fact, Java uses threads to enable the entire environment to be asynchronous. This helps reduce inefficiency by preventing the waste of CPU cycles.
The benefit of Java’s multithreading is that the main loop/polling mechanism is eliminated. One thread can pause without stopping other parts of your program. For example, the idle time created when a thread reads data from a network or waits for user input can be utilized elsewhere. Multithreading allows animation loops to sleep for a second between each frame without causing the whole system to pause. When a thread blocks in a Java program, only the single thread that is blocked pauses. All other threads continue to run.

**Thread Priorities**
Java assigns to each thread a priority that determines how that thread should be treated with respect to the others. Thread priorities are integers that specify the relative priority of one thread to another. As an absolute value, a priority is meaningless; a higher-priority thread doesn’t run any faster than a lower-priority thread if it is the only thread running. Instead, a thread’s priority is used to decide when to switch from one running thread to the next. This is called a context switch. The rules that determine when a context switch takes place are simple:

A thread can voluntarily relinquish control. This is done by explicitly yielding, sleeping, or blocking on pending I/O. In this scenario, all other threads are examined, and the highest-priority thread that is ready to run is given the CPU.
A thread can be preempted by a higher-priority thread. In this case, a lower-priority thread that does not yield the processor is simply preempted—no matter what it is doing— by a higher-priority thread. Basically, as soon as a higher-priority thread wants to run, it does. This is called preemptive multitasking.

**The Thread Class and the Runnable Interface**
Java’s multithreading system is built upon the Thread class, its methods, and its companion interface, Runnable. Thread encapsulates a thread of execution. Since you can’t directly refer to the ethereal state of a running thread, you will deal with it through its proxy, the Thread instance that spawned it. To create a new thread, your program will either extend Thread or implement the Runnable interface.
The Thread class defines several methods that help manage threads. The ones that will be used in this chapter are shown here:

**Method Meaning**
* getName : Obtain a thread’s name.
* getPriority : Obtain a thread’s priority.
* isAlive : Determine if a thread is still running.
* join : Wait for a thread to terminate.
* run : Entry point for the thread.
* sleep : Suspend a thread for a period of time.
* start : Start a thread by calling its run method.

**The Main Thread**
When a Java program starts up, one thread begins running immediately. This is usually called the main thread of your program, because it is the one that is executed when your program begins. The main thread is important for two reasons:
It is the thread from which other “child” threads will be spawned.
Often, it must be the last thread to finish execution because it performs various shutdown actions.
Although the main thread is created automatically when your program is started, it can be controlled through a Thread object. To do so, you must obtain a reference to it by calling the method currentThread( ), which is a public static member of Thread. Its general form is shown here:
```
static Thread currentThread( )
```
This method returns a reference to the thread in which it is called. Once you have a reference to the main thread, you can control it just like any other thread.

**Creating Threads and starting.**
In the most general sense, you create a thread by instantiating an object of type Thread. Java defines two ways in which this can be accomplished:

You can implement the Runnable interface.
You can extend the Thread class, itself.

**Implementing Runnable**
The easiest way to create a thread is to create a class that implements the Runnable interface. Runnable abstracts a unit of executable code. You can construct a thread on any object that implements Runnable. To implement Runnable, a class need only implement a single method called run(), which is declared like this:
```
public void run( )
```
Inside run(), you will define the code that constitutes the new thread. It is important to understand that run() can call other methods, use other classes, and declare variables, just like the main thread can. The only difference is that run( ) establishes the entry point for another, concurrent thread of execution within your program. This thread will end when run() returns.
After you create a class that implements Runnable, you will instantiate an object of type Thread from within that class. Thread defines several constructors. The one that we will use is shown here:
```
Thread(Runnable threadOb, String threadName)
```
In this constructor, threadOb is an instance of a class that implements the Runnable interface.

**The second way to create a thread is to create a new class that extends Thread, and then to**
create an instance of that class. The extending class must override the run( ) method, which is the entry point for the new thread. It must also call start( ) to begin execution of the new thread. Here is the preceding program rewritten to extend Thread:
```
// Create a second thread by extending Thread
class NewThread extends Thread {
NewThread() {
// Create a new, second thread
super("Demo Thread");
System.out.println("Child thread: " + this);
start(); // Start the thread
}
// This is the entry point for the second thread.
public void run() {
try {
for(int i = 5; i > 0; i--) {
System.out.println("Child Thread: " + i);
Thread.sleep(500);
}
} catch (InterruptedException e) {
System.out.println("Child interrupted.");
}
System.out.println("Exiting child thread.");
}
}
class ExtendThread {
public static void main(String args[]) {
new NewThread(); // create a new thread
try {
for(int i = 5; i > 0; i--) {
System.out.println("Main Thread: " + i);
Thread.sleep(1000);
}
} catch (InterruptedException e) {
System.out.println("Main thread interrupted.");
}
System.out.println("Main thread exiting.");
}
}
```
### Using isAlive( ) and join( )

often you will want the main thread to finish last. In the preceding examples, this is accomplished by calling sleep( ) within main( ), with a long enough delay to ensure that all child threads terminate prior to the main thread. However, this is hardly a satisfactory solution, and it also raises a larger question: How can one thread know when another thread has ended? Fortunately, Thread provides a means by which you can answer this question.

Two ways exist to determine whether a thread has finished. First, you can call isAlive( ) on the thread. This method is defined by Thread, and its general form is shown here:
```
final boolean isAlive( )
```
The isAlive( ) method returns true if the thread upon which it is called is still running. It returns false otherwise.
While isAlive( ) is occasionally useful, the method that you will more commonly use to wait for a thread to finish is called join( ), shown here:
```
final void join( ) throws InterruptedException
```
This method waits until the thread on which it is called terminates. Its name comes from the concept of the calling thread waiting until the specified thread joins it. Additional forms of join( ) allow you to specify a maximum amount of time that you want to wait for the specified thread to terminate.

### Synchronization
* When two or more threads need access to a shared resource, they need some way to ensure that the resource will be used by only one thread at a time. The process by which this is achieved is called synchronization. As you will see, Java provides unique, language-level support for it.
* Key to synchronization is the concept of the monitor (also called a semaphore). A monitor is an object that is used as a mutually exclusive lock, or mutex. Only one thread can own a monitor at a given time. When a thread acquires a lock, it is said to have entered the monitor. All other threads attempting to enter the locked monitor will be suspended until the first thread exits the monitor. These other threads are said to be waiting for the monitor. A thread that owns a monitor can reenter the same monitor if it so desires.
* You can synchronize your code in either of two ways. Both involve the use of the synchronized keyword

**Using Synchronized Methods**
Synchronization is easy in Java, because all objects have their own implicit monitor associated with them. To enter an object’s monitor, just call a method that has been modified with the synchronized keyword.
you must serialize access to call( ). That is, you must restrict its access to only one thread at a time. To do this, you simply need to precede call( )’s definition with the keyword synchronized

**The synchronized Statement**
While creating synchronized methods within classes that you create is an easy and effective means of achieving synchronization, it will not work in all cases. To understand why, consider the following. Imagine that you want to synchronize access to objects of a class that was not designed for multithreaded access. That is, the class does not use synchronized methods. Further, this class was not created by you, but by a third party, and you do not have access to the source code. Thus, you can’t add synchronized to the appropriate methods within the class. How can access to an object of this class be synchronized? Fortunately, the solution to this problem is quite easy: You simply put calls to the methods defined by this class inside a synchronized block.

This is the general form of the synchronized statement:
```
synchronized(object) {
// statements to be synchronized
}
```
**Suspending, Resuming, and Stopping Threads**
Sometimes, suspending execution of a thread is useful. For example, a separate thread can be used to display the time of day. If the user doesn’t want a clock, then its thread can be suspended. Whatever the case, suspending a thread is a simple matter. Once suspended, restarting the thread is also a simple matter. The mechanisms to suspend, stop, and resume threads differ between early versions of Java, such as Java 1.0, and modern versions, beginning with Java 2. Although you should use the modern approach for all new code, you still need to understand how these operations were accomplished for earlier Java environments. For example, you may need to update or maintain older, legacy code. You also need to understand why a change was made. For these reasons, the next section describes the original way that the execution of a thread was controlled, followed by a section that describes the modern approach.