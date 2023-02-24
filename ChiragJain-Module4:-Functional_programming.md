# Functional Programming

Functional programming is a programming paradigm that focuses on the use of functions to perform operations and transformations on data. In functional programming, functions are treated as first-class citizens, meaning they can be used as values, passed as arguments to other functions, and returned as results from functions.
It is a declarative type of programming style. Its main focus is on “what to solve” in contrast to an imperative style where the main focus is “how to solve”. It uses expressions instead of statements.

**Programming Languages that support functional programming:**
Haskell, JavaScript, Python, Scala, Erlang, Lisp, ML, Clojure, OCaml, Common Lisp, Racket. 

**Concepts of functional programming:**
![image](https://user-images.githubusercontent.com/103531814/221101892-f214bc05-43f1-4a19-a370-321c45952131.png)

![image](https://user-images.githubusercontent.com/103531814/221103608-1af656e0-488f-4b67-af26-d86685acfe0c.png)


**Advantages:**  

* Pure functions are easier to understand because they don’t change any states and depend only on the input given to them. Whatever output they produce is the return value they give. Their function signature gives all the information about them i.e. their return type and their arguments.
* The ability of functional programming languages to treat functions as values and pass them to functions as parameters make the code more readable and easily understandable.
* Testing and debugging is easier. Since pure functions take only arguments and produce output, they don’t produce any changes don’t take input or produce some hidden output. They use immutable values, so it becomes easier to check some problems in programs written uses pure functions.
* It is used to implement concurrency/parallelism because pure functions don’t change variables or any other data outside of it.
* It adopts lazy evaluation which avoids repeated evaluation because the value is evaluated and stored only when it is needed.

**Disadvantages:**  

* Sometimes writing pure functions can reduce the readability of code.
* Writing programs in recursive style instead of using loops can be bit intimidating.
* Writing pure functions are easy but combining them with the rest of the application and I/O operations is a difficult task.
* Immutable values and recursion can lead to decrease in performance.