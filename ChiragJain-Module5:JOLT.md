### JSON
* JSON stands for JavaScript Object Notation.
* JSON is a File format. JSON is a language-independent data format. It was derived from JavaScript, but many modern programming languages include code to generate and parse JSON-format data.
* JSON is often used to transmit data between a server and a web application.
* A JSON object is a collection of key-value pairs, where the keys are strings and the values can be strings, numbers, booleans, arrays, or other JSON objects.

### What is Jolt.

* JOLT - **J**s**O**n **L**anguage for **T**ransform
* Jolt is a JSON to JSON transformation Open Source library written in Java where the "specification" for the transform is itself a JSON document.
* Jolt operates on a JSON object, which is represented as a Java Map. The transformation specifications, also known as "Jolt specs", are written in JSON format and describe how the input JSON object should be transformed into the desired output JSON object.
*  It provides a simple way to convert JSON data into a new structure by specifying a set of transformation rules in JSON format.

### BASIC STRUCTURE OF JOLT
![image](https://user-images.githubusercontent.com/103531814/230388936-40f4bd01-9ad0-4056-94ab-a00137ff7489.png)

**JOLT Transformation**

The transformation process in JOLT involves creating a set of JSON specifications or rules, called JOLT specifications or JOLT chains, that describe how the input JSON should be transformed. These specifications define the operations that should be performed on the input JSON data, such as removing or renaming fields, changing the data types, or modifying the structure of the data.

JOLT specifications are created using a simple syntax that consists of a series of key-value pairs. The keys in these pairs represent the input JSON fields, while the values represent the desired output fields or transformations. JOLT supports a variety of transformation operations, including shift, default, remove, and modify.


