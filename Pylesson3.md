# Pylesson Part 3: and Flask

## Python Classes

- Classes can be thought of as blueprints for creating objects. When I define a Customer class using the class keyword, I haven't actually created a customer. Instead, what I've created is a sort of instruction manual for constructing "customer" objects.

- Basic class would look like:
  ```python
  class bootCamp:
    variable = "here"

    def __init_(self):
      print("This is a message")
  ```

- To create an instance of the class:

  `myobject = bootCamp()`

- To acess a class variable using the instance, just use dot notation

  `myobject.variable`

- You can create multiple instances of the same object and they will remain independent of each other:

  ```Python
  class bootCamp:
    variable = "here"

    def function(self):
      print("This is a message")

  myobjecta = bootCamp()
  myobjectb = bootCamp()

  myobjectb.variable = "car"

  print(myobjecta.variable) #"here"
  print(myobjectb.variable) #"car"

- Access a function the same way you would an variable:

  `myobjecta.function()`

- That above would print out "This is a message"

- Also notice that we used `self` in the definition of the function up above. When you call the function using an instance, `self` is the instance.

- For example, say we have a `Customer` class. And in that class we have a `withdraw` function with 2 parameters. `self` and `amount`. Now we create a `Cam` instance.
- `cam.withdraw(50.0)` is just shorthand for `Customer.withdraw(cam, 50.0)`




## Python Web servers
- often see [Django](https://www.djangoproject.com/) as well.

- Django is a "batteries included" library which is good because it comes with a lot of the things you will commonly work with out of the box, but it is also can be cumbersome for quick, one-off applications because you need to set up so many things in order to get it running.

- Flask, however, is an incredibly slim framework that is syntacticly nearly identical to Express.js. It is also highly extensible if you want to build some features into it later.

- Flask's weaknesses include the fact that it is missing so many things, but because of that there is very little bloat.

- If you don't remember modules, please go back to lesson 1

## Flask Servers

- We will first start with the most simple "Hello World"

  ```Python

    from flask import Flask
    app = Flask(__name__)

    @app.route('/')
    def hello_world():
        return 'Hello, World!'

    if __name__=="__main__":
    	app.run(debug=True)

  ```

- class question: what parts of this seem familiar?
  - should point out the route in the decorator as well as the function being the name for that route

- This code is broken into three main blocks
  - First, the two lines at the top of the file import the Flask library and then create a new Flask app using the constructor. Analogous to requiring Express.js and creating a new app()
  - Second, and this is the main block of code, we define the route and assign it functionality. `@app.route('/')` is known as a "decorator". we'll come back to this in just a bit but just know it lets us refer to the function that _immediately_ follows the decorator on the next line. The hello_world() function creates the behavior of what the route does. Note, python _does_ have anonymous functions, but they are used in an entirely different way than js.
  - Finally, we have this "if" statement block. `__name__` is a variable given to files that are running in the python environment. This if statement checks whether the application that is currently running is the main file in the environment. If it's not, it will not run the app under the presumption that some _other_ file is currently running this application's functions.
- mention [performance](http://klen.github.io/py-frameworks-bench/) of flask vs other frameworks, and that Django, while popular, isn't as fast at some tasks.
- Ultimately, the consideration of a framework often comes down to dev time vs performance, and flask makes it very simple to achieve high throughput for both.



## Heroku Deployment

- Heroku doesn't actually start a (software) server by itself. The ubuntu environment expects us to start the server and listeners ourselves. Note that with our node projects, we created a package.json that included instructions for how to start the server under `npm start`. With python, we need something to start the server for us, and for that we use gunicorn.

- gunicorn is a software server used to deploy python servers of many languages and libraries, and we will walk through that deployment right now. In order to launch a python server we need to first

```Markdown

  Basic steps to create a Flask Heroku project

  1.  create your project
  2.  pip install flask gunicorn
  3.  pip freeze > requirements.txt
  4.  touch Procfile
  5.  in Procfile:
      web: gunicorn app:app
  6.  heroku create; git add, commit, push

```

1. Create your project by any means you normally do. you may need to create a virtual environment by using `virtualenv` or `pipenv` or `conda`
3. pip freeze will create a listing of the packages used in the current environment. the right arrow is a command line utility that stores the output of the first command into the second argument -- we save the requirements into requirement.txt
4. Heroku, immediately upon finishing reading your requirements, looks for a file known as `Procfile`. Know that this is **NOT** `Procfile.txt` or `Procfile.md`, it must be, caps-sensitive- **EXACTLY** `Procile`.
5. The Procfile essentially contains instructions for the Heroku server to carry out immediately upon loading,  `web: gunicorn app:app` essentially says start the web application using gunicorn, the app will be called app (this assumes that your application is called app.py)
6. standard pushing to heroku
