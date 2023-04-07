## JSON
* JSON or JavaScript Object Notation is quite a popular data exchange format.
* JSON is a File format. JSON is a language-independent data format. It was derived from JavaScript, but many modern programming languages include code to generate and parse JSON-format data.
* JSON is often used to transmit data between a server and a web application.
* A JSON object is a collection of key-value pairs, where the keys are strings and the values can be strings, numbers, booleans, arrays, or other JSON objects.

## JOLT

* JOLT - **J**s**O**n **L**anguage for **T**ransform
* Jolt is a JSON to JSON transformation Open Source library written in Java where the "specification" for the transform is itself a JSON document.
* Jolt operates on a JSON object, which is represented as a Java Map. The transformation specifications, also known as "Jolt specs", are written in JSON format and describe how the input JSON object should be transformed into the desired output JSON object.
*  It provides a simple way to convert JSON data into a new structure by specifying a set of transformation rules in JSON format.

## Basic Structure of Jolt
![image](https://user-images.githubusercontent.com/103531814/230388936-40f4bd01-9ad0-4056-94ab-a00137ff7489.png)

### JOLT Transformation

The transformation process in JOLT involves creating a set of JSON specifications or rules, called JOLT specifications or JOLT chains, that describe how the input JSON should be transformed. These specifications define the operations that should be performed on the input JSON data, such as removing or renaming fields, changing the data types, or modifying the structure of the data.

JOLT specifications are created using a simple syntax that consists of a series of key-value pairs. The keys in these pairs represent the input JSON fields, while the values represent the desired output fields or transformations. JOLT supports a variety of transformation operations, including shift, default, remove, and modify.

## Advantages and Disadvantages of JOLT

**Advantages**
* Minimizes the code in Java applications.
* Faster data transformation.
* Spec can be reused and can be useful to transform the same type of data with some changes.

**Disadvantages**
* Requirement of high memory as it stores whole objects rather than a stream.
* No stable release.
* It is difficult to write a spec for a complex JSON.

## Operations In JOLT

**There are several types of operations in JOLT. They are:**

* shift

* default

* remove

* sort

* cardinality

* modify-default-beta

* modify-overwrite-beta

### shift
Used to change the structure of a JSON, keeping the values contained in that same JSON.

Example -

**Input**
```
{ 
  "client": { 
    "name": "Sample Client", 
    "email": "sample-client@email.com", 
    "ssn": "123.456.789.10", 
    "birthDate": "02/15/1985", 
    "address": "Sample Client street, 123",
    "country": "United States",
    "number": "8888-8888"
  } 
}
```
**Spec:**
```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "customer.fullName",
        "birthDate": "customer.birthDate",
        "address": "customer.address.street",
        "country": "customer.address.country",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]
```
**Explanation -**

Through the "." (dot) notation, we are able to define levels in the new JSON that we want to create. With "name":"customer.fullName" we take the value of the field name and throw it into the field fullName inside of the object customer, and in "address":"customer.address.street" we take the value of the field address and throw it into the field street inside of the object address which will also be contained in the object costumer.

**output:**
```
{
  "customer" : {
    "fullName" : "Sample Client",
    "birthDate" : "02/15/1985",
    "address" : {
      "street" : "Sample Client street, 123",
      "country" : "United States"
    },
    "phoneNumber" : "8888-8888",
    "mobileNumber" : "8888-8888"
  }
}
```

### default

It is used to add new fields or objects in a JSON if they don't already exist.

Example -

**Input**
```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
```

**Spec:**

```
[
  {
    "operation": "default",
    "spec": {
      "customer": {
        "birthDate": "01/01/1970"
      }
    }
  }
]
```

output:
```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```

### remove
Used to remove fields or objects from a JSON.

Example -

**Input**
```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```
**Spec:**
```
[
  {
    "operation": "remove",
    "spec": {
      "customer": {
        "birthDate": ""
      }
    }
  }
]
```
**output:**
```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
```
### sort

Used to sort fields and objects in JSON in alphabetical order.

Example -

**Input**
```
{
  "employee": {
    "phone": "9 9999-9999",
    "name": "Employee Sort",
    "birthDate": "01/01/1980",
    "role": "JOLT Analyst"
  }
}
```
**Spec:**
```
[
  {
    "operation": "sort"
  }
]
```

**output:**
```
{
  "employee": {
    "birthDate": "01/01/1980",
    "name": "Employee Sort",
    "phone": "9 9999-9999",
    "role": "JOLT Analyst"
  }
}
```

### cardinality
Used to transform simple fields and objects into lists of objects and vice-versa.

Example -

**Input**
```
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}
```
**Spec:**
```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```
**output:**
```
{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    }
  ]
}
```
### modify-default-beta

modify-default-beta will assign a value to a field if it does not exist

Example -

**Input**
```
{
  "student": {
    "name": "sanskar soni",
    "scores": [
      1,
      2,
      3,
      4
    ]
  }
}
```
**Spec:**
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "student": {
        "name": "=toUpper(@(1,name))",
        "maxScore": "=max(@(1,scores))"
      }
    }
    }
]
```
**output:**
```
{
  "student" : {
    "name" : "SANSKAR SONI",
    "scores" : [ 1, 2, 3, 4 ],
    "maxScore" : 4
  }
}
```

### modify-overwrite-beta
modify-overwrite-beta will overwrite any value even if the field already exists.

Example -

**Input**
```
{
  "student": {
    "name": "sanskar soni",
    "scores": [
      1,
      2,
      3,
      4
    ]
  }
}
```
**Spec:**
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "student": {
        "name": "=toUpper(@(1,name))",
        "maxScore": "=max(@(1,scores))"
      }
    }
    }
]
```
**output:**
```
{
  "student" : {
    "name" : "sanskar soni`",
    "scores" : [ 1, 2, 3, 4 ],
    "maxScore" : 4
  }
}
```
