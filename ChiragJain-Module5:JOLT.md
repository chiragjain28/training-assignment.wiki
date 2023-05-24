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

The transformation process in JOLT involves creating a set of JSON specifications or rules, called JOLT specifications or JOLT chains, that describe how the input JSON should be transformed. These specifications define the operations that should be performed on the input JSON data, such as removing fields , modifying the structure of the data.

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

## Alternatives to Jolt-
### 1. jq
command-line JSON processor jq is written in portable C, and it has zero runtime dependencies. You can download a single binary, scp it to a faraway machine of the same type, and expect it to work.

### 2. JsonPath
Extract data from JSON using XPATH like syntax. Written in Java.

### 3. JsonSurfer
Streaming JsonPath processor dedicated to processing big and complicated JSON data. Written in Java.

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

Its use consists in navigating the JSON structure to the field or object that we want to get its value and then informing us where this value should be placed in the new JSON that we want.

Example -

**Input**
```
{ 
  "client": { 
    "name": "Chirag Jain", 
    "email": "cjain@email.com", 
    "ssn": "123.456.789.10", 
    "birthDate": "02/15/1985", 
    "address": "Sample Client street, 123",
    "country": "india",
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
    "fullName" : "Chirag Jain",
    "birthDate" : "02/15/1985",
    "address" : {
      "street" : "Sample Client street, 123",
      "country" : "india"
    },
    "phoneNumber" : "8888-8888",
    "mobileNumber" : "8888-8888"
  }
}
```

### default

It is used to add new fields or objects in a JSON if they don't already exist.
Its use consists in navigating the JSON structure to the desired level and inserting the field or object with its respective value.
 Note : In case the field declared in the transformation already exists in the input JSON, the transformation will have no effect.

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
Its use consists in navigating the input JSON structure to the desired level and informing the field to be removed.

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

Note : When we transform a list of objects to a simple field or object, only the first element of the list will be considered.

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
    "name": "Chirag",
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
    "name" : "CHIRAG",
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
    "name": "chirag jain",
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
    "name" : "chirag jain",
    "scores" : [ 1, 2, 3, 4 ],
    "maxScore" : 4
  }
}
```

**Four different cases-**
```
                              modify-default-beta     modify-overwrite-beta
Field already exists          No effect               Field value gets changed
Field doesn't exists          New field added         New field added 
```
## Wildcards in JOLT

### &

It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. This wildcard is based on the navigation made during the transformation.

Usage: RHS
Operation: shift

Example:

Input:

```
{
  "name": "Client Example",
  "email": "[client-example@email.com](mailto:client-example@email.com)"
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "name": "client.&",
      "email": "client.&"
    }
  }
]
```

Output:

```
{
  "client": {
    "name": "Client Example",
    "email": "[client-example@email.com](mailto:client-example@email.com)"
  }
}
```

### * (asterisk)

References all fields and objects in a JSON without having to make their names explicit in the transformation.

Usage: LHS
Operations: shift, remove, cardinality, modify-default-beta e modify-overwrite-beta

Example:

Input:

```
{
  "name": "Customer Example",
  "email": "[cliente-exemplo@email.com](mailto:cliente-exemplo@email.com)",
  "document": "1234567890",
  "birthDate": "10/31/1990",
  "address": "Customer Example Street"
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "*": "customer.&",
      "document": "customer.ssn"
    }
  }
]
```

Output:

```
{
  "customer": {
    "name": "Customer Example",
    "email": "[client-example@email.com](mailto:client-example@email.com)",
    "document": "1234567890",
    "birthDate": "10/31/1990",
    "address": "Customer Example Street"
  }
}
```


### @

References the value of a field or object contained in the input JSON, but has different effects depending on its usage.

Usage: LHS e RHS
Operations: shift (LHS e RHS), modify-default-beta (RHS) e modify-overwrite-beta (RHS).

Example:

Input:

```
{
  "key": "code",
  "value": "123-ABC"
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]
```

Output:

```
{
  "product": {
    "code": "123-ABC"
  }
}
```


### $

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

Usage: LHS
Operations: shift

Example:

Input:

```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
```

Output:

```
{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}
```


### #

If used in LHS, it has the function of entering values manually in the output JSON.

In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

Usage: LHS e RHS
Operations: shift

Example:

Input:

```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "weight": 25
  }
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#DEFAULT-CATEGORY": "product.category"
      }
    }
  }
]
```

Output:

```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
```


### | (pipe)

It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

Usage: LHS
Operations: shift

Example:

Input:

```
{
  "customer": {
    "fullName": "Customer Example",
    "email": "[customer-example@email.com](mailto:customer-example@email.com)"
  }
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.nome",
        "email": "customer.&"
      }
    }
  }
]
```

Output:

```
{
  "customer": {
    "name": "Customer Example",
    "email": "[customer-example@email.com](mailto:customer-example@email.com)"
  }
}
```

## JOLT Functions

**String**

INPUT JSON

```
{
  "STRING": {
    "product": "Product A",
    "company": "company a",
    "value": "100",
    "measureWithSpaces": "  10 meters "
  }
}

```
OUTPUT JSON

```
{
  "STRING" : {
    "product" : "product a",
    "company" : "COMPANY A",
    "value" : "AAA100",
    "measureWithSpaces" : "  10 meters ",
    "product_company" : "product a_COMPANY A",
    "joinProductCompany" : "product a - COMPANY A",
    "splitProductCompany" : [ "product a ", " COMPANY A" ],
    "substringProduct" : "prod",
    "measure" : "10 meters"
  }
}
```

JOLT SPEC

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "STRING": {
        "product": "=toLower(@(1,product))",
        "company": "=toUpper(@(1,company))",
        "product_company": "=concat(@(1,product),'_',@(1,company))",
        "joinProductCompany": "=join(' - ',@(1,product),@(1,company))",
        "splitProductCompany": "=split('[-]',@(1,joinProductCompany))",
        "substringProduct": "=substring(@(1,product),0,4)",
        "value": "=leftPad(@(1,value),6,'A')",
        "measure": "=trim(@(1,measureWithSpaces))"
      }
    }
   }
]
```

**Number**

INPUT JSON

```
{
  "NUMBER": {
    "array": [3,5,2,7,1],
    "negativeValue": -100,
    "positiveValue": 50
  }
}

```
OUTPUT JSON

```
{
  "NUMBER" : {
    "array" : [ 3, 5, 2, 7, 1 ],
    "negativeValue" : -100,
    "positiveValue" : 50,
    "minArray" : 1,
    "maxArray" : 7,
    "absoluteValue" : 100,
    "averageArray" : 3.6,
    "sumArray" : 18,
    "subtrArray" : 30,
    "division" : 25.0,
    "divisionRound" : 16.667
  }
}

```

JOLT SPEC

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "NUMBER": {
        "minArray": "=min(@(1,array))",
        "maxArray": "=max(@(1,array))",
        "absoluteValue": "=abs(@(1,negativeValue))",
        "averageArray": "=avg(@(1,array))",
        "sumArray": "=intSum(@(1,array))",
        "subtrArray": "=intSubtract(@(1,positiveValue), 20)",
        "division": "=divide(@(1,positiveValue),2)",
        "divisionRound": "=divideAndRound(3,@(1,positiveValue),3)"
      }
    }
  }
]
```

**Type** 
     
INPUT JSON

```
{
  "TYPE": {
    "value": 10.5,
    "stringBoolean": "true",
    "objectWithNull": {
      "fielWithValue": "ABC",
      "nullField": null
    }
  }
}

```
OUTPUT JSON

```
{
  "TYPE" : {
    "value" : 10.5,
    "stringBoolean" : 4,
    "objectWithNull" : {
      "fielWithValue" : "ABC"
    },
    "integerValue" : 10,
    "booleano" : true,
    "stringValue" : "10.5"
  }
}

```

JOLT SPEC

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "TYPE": {
        "integerValue": "=toInteger(@(1,value))",
        "booleano": "=toBoolean(@(1,stringBoolean))",
        "stringValue": "=toString(@(1,value))",
        "stringBoolean": "=size",
        "objectWithNull": "=recursivelySquashNulls"
      }
    }
  }
]

```

**List**

INPUT JSON

```
{
  "LIST": {
    "array": ["c","t","m","a"],
    "stringField": "123"
  }
}

```
OUTPUT JSON

```
{
  "LIST" : {
    "array" : [ "c", "t", "m", "a" ],
    "stringField" : "123",
    "arrayFirstItem" : "c",
    "arrayLastItem" : "a",
    "arrayElement" : "m",
    "fieldToList" : [ "123" ],
    "orderedArray" : [ "a", "c", "m", "t" ]
  }
}

```

JOLT SPEC

```
{
  "LIST": {
    "arrayFirstItem": "=firstElement(@(1,array))",
    "arrayLastItem": "=lastElement(@(1,array))",
    "arrayElement": "=elementAt(2,@(1,array))",
    "fieldToList": "=toList(@(1,stringField))",
    "orderedArray": "=sort(@(1,array))"
  }
}

```

## Important Transformations

### Map to list
![image](https://user-images.githubusercontent.com/103531814/230615115-1f669746-6470-4d22-84f1-4c54a0925317.png)

### List to Map

![image](https://user-images.githubusercontent.com/103531814/230615623-1c2d7658-c442-4678-91f6-eb4f5aff3928.png)

