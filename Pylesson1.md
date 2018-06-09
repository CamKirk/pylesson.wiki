# Pylesson Part 1
----------------------
- todo: scoping, conditionals, file manipulation (.open() and/or with), consideration for data science v web programming

- todo: looping over objects and layers deeper. continue in loops. \*args and \**kwargs

## Python 2 vs 3
  - Python 3 was released in 2008, and was not backwards compatable Py2. Due to that many developers were unwillling to switch to python 3. It is suggested you learn Python3 as it is more widely supported nowadays, and more importantly, it is semantically correct. Python 2 is not updated anymore. If you HAVE to use Py2, make sure to future proof your application.

  ### Installation and Motivations
      - Run anaconda.  If you are learning python for the sake of data science/ML, you should be using anaconda. If you aren't, there are other general purpose programming languages. What is anaconda? It is an environment used to install much of the packages surrounding data science and statistical modeling, and it can help you get things installed right the first time. The entire anaconda community is rapidly growing as a result of this toolset, and currently dominates the data scene.

      - Because this is a web dev course, we will be focusing on python for _web_-based applications, but, similar to javascript, it is python is a general-purpose language applicable to other uses. We will try and mix in a bit of data science for those who are interested.

        - For this demo, we will be using Jupyter notebook. Those of  you familiar with Mathematica will be right at home.


  ## Styling

  - Unlike javascript, indentation (4 spaces) in python SERIOUSLY matters. If you indent poorly, your code simply will not run.
  - Goodbye semicolons!
  - naming conventions are NOT the same as js! see https://www.python.org/dev/peps/pep-0008/ or https://google.github.io/styleguide/pyguide.html
  - use `import this` to show the general ideas behind python

  ## Variables

  1. Like JS, everything in Python is an object. That means you don't need to tell your program what type of variable a var will be when you declare it.
      ```python
      x = 1
      print(x)
      ```
  2. Python supports several types of numbers - integers and floating point numbers. (And more complicated stuff too, but we're not going into that)
      - Integers: myint = 7
      - Floating Point: myfloat = 7.0 OR myfloat = float(7)
      ```python
      #Integers
      myInt=7
      print(myInt)
      myFloat= 8
      print(myFloat)
      ```
  3. Strings are single or double quotes just like js
      - mystring = 'hello'
      - mystring = "hello"

  4. Arithmetic and Concatenation works just like in js
      - (examples here?)
  5. Assignments can be done on more than one variable at the same time
      ```python
      a,b = 3,4
      print(a)
      print(b)```
  6. To console out your operations, use the `print()` function. Just like log(), but it's print() instead
      - print(1+1) //2
  7. Comments are denoted by '#'

  ## Lists
      - Lists are a lot like arrays. They can contain any variable type and as many of them as you want. Lists can also be iterated over just like arrays. The method of building them is where the paths diverge.

      ```python

            mylist = []
            mylist.append(1)
            print(mylist[0]) #prints 1

      ```

  ## Tuples
      Similar to lists, but immutable
      initialized using `()`

      ```python
          mytuple = ('1','fred', 123)

      ```

  ## Sets

      Similar to lists, contain only UNIQUE values

  ## Dictionaries

      They're JS objects.
      can't use dot notation, MUST use box notation to access/modify

  ## Operators
      For the most part, operators are the same as js with a few additional features
      1. Instead of Math.pow in js, in py you can use two asterisk for exponents
          - squared = 7 ** 2 //49
          - cubed = 2 ** 3 //8
      2. Adding lists

## If with conditionals

    and/or
    - Python uses the _words_ `and` and `or` for compound conditionals

    ```python

    x=2
    y=3

    if x == 2 and y == 3:
    print('banana')
    else:
    print('pineapple')


    if x == 2 or x == 3:
    print('stark')
    else:
    print('lannister')

    ```

    - In example two, what if we instead wrote `if x==2 or 3`? "truthy" values are still a thing!

  ## Functions
    - using functions again analogous to js

    ```python
      print("hello world")
    ```

    - writing our own functions begins with the `def <funcName>(args):` tag. notice the ending semicolon. all content inside of of the function _must_ use correct indentation

    ```python

      x = 3

      def printSomeStuff(things):
        print(x)
        print('some')
        print(things)
        print('also stuff')

      printSomeStuff('dinosaurs')

    ```

    - notice the presence of both global variables and arguments


  ## For Loop
  1. The basic `for` loop works like a `forEach` in js.
      ```python
      # Prints out 2 3 5 7
      primes = [2,3,5,7]
      for prime in primes:
          print(prime)
      ```
  2. To run a for loop for a specific amount of iterations, use the range() function
      ```python
      # Prints out the numbers 0,1,2,3,4
      for x in range(5):
          print(x)
      ```
  ## While Loop
  1. `While` loops work the same as js. Note that for conditional testing in python, there is no triple equals signs because of the fact that it is a statically typed language
      ```python
      # Prints out 0,1,2,3,4

      count = 0
      while count < 5:
          print(count)
          count += 1  # This is the same as count = count + 1
      ```
  ## Break and Continue
  1. Use `break` to end a loop
      ```python
      # Prints out 0,1,2,3,4

      count = 0
      while True:
          print(count)
          count += 1
          if count >= 5:
              break
      ```

  ## Else
  1. We can actually use `else` along with a loop in python
      ```python
      # Prints out 0,1,2,3,4 and then it prints "count value reached 5"

      count=0
      while(count<5):
          print(count)
          count +=1
      else:
          print("count value reached %d" %(count))
      ```

      ```python
      # Prints out 1,2,3,4
      for i in range(1, 10):
          if(i%5==0):
              break
          print(i)

          else:
          print("this is not printed because for loop is terminated because of break but not due to fail in condition")
      ```
      * When using else in conjunction with break or continue, note that if break is used, it skips the following else. If continue is used, else block will run after loop finishes.

  ## Modules
    - cam will cover this
