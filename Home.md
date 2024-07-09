Welcome to the Business-Analytics-Journey wiki!


`class Person:`

  `def __init__(self, name):`

    `self.name = name`

  `def greeting(self):`

    `'''Outputs a message with the name of the person'''`

    `print("Hello! My name is {name}.".format(name=self.name)) `

`help(Person)`
--

In addition to the __init__ constructor special method, there is also the __str__ special method. This method allows us to define how an instance of an object will be printed when it’s passed to the print() function. If an object doesn’t have this special method defined, it will wind up using the default representation, which will print the position of the object in memory. Not super useful. Here is our Apple class, with the __str__ method added:

![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/de3e826b-abd0-44bc-b235-8710ef57c7f2)



`class Person:`

    `def __init__(self, name):`

        `self.name =name`

    `def greeting(self):`

        `# Should return "hi, my name is " followed by the name of the Person.`

        `return print("hi, my name is ", self.name)`

`# Create a new instance with a name of your choice`

`some_person = Person('Márcia')  `

`# Call the greeting method`

`print(some_person.greeting())`


What Is a Method?
Calling methods on objects executes functions that operate on attributes of a specific instance of the class. This means that calling a method on a list, for example, only modifies that instance of a list, and not all lists globally. We can define methods within a class by creating functions inside the class definition. These instance methods can take a parameter called self which represents the instance the method is being executed on. This will allow you to access attributes of the instance using dot notation, like self.name, which will access the name attribute of that specific instance of the class object. When you have variables that contain different values for different instances, these are called instance variables.


![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/33fa7db0-372f-467d-a615-8e5fa177ec11)

OOP

Classes and Objects in Detail
We can use the type() function to figure out what class a variable or value belongs to. For example, type(" ") tells us that this is a string class. The only attribute in this case is the string value, but there are a bunch of methods associated with the class. We've seen the upper() method, which returns the string in all uppercase, as well as isnumeric() which returns a boolean telling us whether or not the string is a number. You can use the dir() function to print all the attributes and methods of an object. Each string is an instance of the string class, having the same methods of the parent class. Since the content of the string is different, the methods will return different values. You can also use the help() function on an object, which will return the documentation for the corresponding class. This will show all the methods for the class, along with parameters the methods receive, types of return values, and a description of the methods.

type, dir, contents is different (all attributes and methods of class
help: tell us how to use them (methods), say parameters and return type, when is optional they have between square brackets [parameter optional]
q to quit of documentation
Dot notation: lets you acess any of the abilities the object have (called methods) or information it might store (called attributes)
set or retrieve object attributes, call methods associated with the class.

`class Apple:`

  `qtd = 0 (gramas)`

  `def set_qtd(qt):`

    `self.qtd = qt`

  `def eat(proportion):`

    `self.qtd -= proportion`

`class Dog:`

  `years = 0`

  `def dog_years(self):`

    `return self.years * 7`
    
`fido=Dog()`

`fido.years=3`

`print(fido.dog_years())`
