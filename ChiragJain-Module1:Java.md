# Java Fundamentals

## Declarations and Access Controls
Creating a variable is also referred to as declaring a variable. To create a variable in Java, you must specify its data type and name.
```
int number = 25 // Integer type variable 
String str = "Chirag" // String type Variable
```
#### Identifiers Declaration:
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
#### Access Modifiers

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

