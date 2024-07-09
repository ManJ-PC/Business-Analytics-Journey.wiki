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




Question 1
Let’s test your knowledge of using dot notation to access methods and attributes in an object. Let’s say we have a class called Birds. Birds has two attributes: color and number. Birds also has a method called count() that counts the number of birds (adds a value to number). Which of the following lines of code will correctly print the number of birds? Keep in mind, the number of birds is 0 until they are counted!

1 / 1 point

`bluejay.number = 0`

`print(bluejay.number)`


`print(bluejay.number.count())`


`bluejay.count()`

`print(bluejay.number)`


`print(bluejay.number)`

Correct
Nice job! We must first call the count() method, which will populate the number attribute, allowing us to print number and receive a correct response.

2.
Question 2
Creating new instances of class objects can be a great way to keep track of values using attributes associated with the object. The values of these attributes can be easily changed at the object level.  The following code illustrates a famous quote by George Bernard Shaw, using objects to represent people. Fill in the blanks to make the code satisfy the behavior described in the quote. 
![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/33fa7db0-372f-467d-a615-8e5fa177ec11)

`# “If you have an apple and I have an apple and we exchange these apples then`

`# you and I will still each have one apple. But if you have an idea and I have`

`# an idea and we exchange these ideas, then each of us will have two ideas.”`

`# George Bernard Shaw`

`class Person:`

    `apples = 0`

    `ideas = 0`

`johanna = Person()`

`johanna.apples = 1`

`johanna.ideas = 1`

`martin = Person()`

`martin.apples = 2`

`martin.ideas = 1`

`def exchange_apples(you, me):`

`#Here, despite G.B. Shaw's quote, our characters have started with       #different amounts of apples so we can better observe the results. `

`#We're going to have Martin and Johanna exchange ALL their apples with #one another.`

`#Hint: how would you switch values of variables, `

`#so that "you" and "me" will exchange ALL their apples with one another?`

`#Do you need a temporary variable to store one of the values?`

`#You may need more than one line of code to do that, which is OK. `

    `tmp = you.apples`

    `you.apples = me.apples`

    `me.apples = tmp`

    `return you.apples, me.apples`

    
`def exchange_ideas(you, me):`

    `#"you" and "me" will share our ideas with one another.`

    `#What operations need to be performed, so that each object receives`

    `#the shared number of ideas?`

    `#Hint: how would you assign the total number of ideas to `

    `#each idea attribute? Do you need a temporary variable to store `

    `#the sum of ideas, or can you find another way? `

    `#Use as many lines of code as you need here.`

    `total = you.ideas + me.ideas `

    `you.ideas = me.ideas = total`

    `return you.ideas, me.ideas`


`exchange_apples(johanna, martin)`

`print("Johanna has {} apples and Martin has {} apples".format(johanna.apples, martin.apples))`

`exchange_ideas(johanna, martin)`

`print("Johanna has {} ideas and Martin has {} ideas".format(johanna.ideas, martin.ideas))`


Correct
Awesome! You’re getting used to using instances of class
objects and assigning them attributes!

Question 3
The City class has the following attributes: name, country (where the city is located), elevation (measured in meters), and population (approximate, according to recent statistics). Fill in the blanks of the max_elevation_city function to return the name of the city and its country (separated by a comma), when comparing the 3 defined instances for a specified minimal population. For example, calling the function for a minimum population of 1 million: max_elevation_city(1000000) should return "Sofia, Bulgaria". 

``# define a basic city class`
`class City:`

	`name = ""`

	`country = ""`

	`elevation = 0 `

	`population = 0`

`# create a new instance of the City class and`

`# define each attribute`

`city1 = City()`

`city1.name = "Cusco"`

`city1.country = "Peru"`

`city1.elevation = 3399`

`city1.population = 358052`

`# create a new instance of the City class and`

`# define each attribute`

`city2 = City()`

`city2.name = "Sofia"`

`city2.country = "Bulgaria"`

`city2.elevation = 2290`

`city2.population = 1241675`

`# create a new instance of the City class and`

`# define each attribute`

`city3 = City()`

`city3.name = "Seoul"`

`city3.country = "South Korea"`

`city3.elevation = 38`

`city3.population = 9733509`


`def max_elevation_city(min_population):`

	`# Initialize the variable that will hold `

`# the information of the city with `

`# the highest elevation `

	`return_city = City()`


	`# Evaluate the 1st instance to meet the requirements:`

	`# does city #1 have at least min_population and`

	`# is its elevation the highest evaluated so far?`

	`if city1.population > min_population and city1.elevation > return_city.elevation: # Netherlands `

		`return_city = city1`

	`# Evaluate the 2nd instance to meet the requirements:`

	`# does city #2 have at least min_population and`

	`# is its elevation the highest evaluated so far?`

	`if city2.population > min_population and city2.elevation > return_city.elevation: `

		`return_city = city2`

	`# Evaluate the 3rd instance to meet the requirements:`

	`# does city #3 have at least min_population and`

	`# is its elevation the highest evaluated so far?`

	`if city3.population > min_population and city3.elevation > return_city.elevation:`

		`return_city = city3`

	`#Format the return string`

	`if return_city.name:`

		`return return_city.name + ", " + return_city.country`

	`else:`

		`return ""`

`print(max_elevation_city(100000)) # Should print "Cusco, Peru"`

`print(max_elevation_city(1000000)) # Should print "Sofia, Bulgaria"`

`print(max_elevation_city(10000000)) # Should print ""``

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
