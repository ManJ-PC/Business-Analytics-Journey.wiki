Welcome to the Business-Analytics-Journey wiki!

![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/33fa7db0-372f-467d-a615-8e5fa177ec11)

OOP

Classes and Objects in Detail
We can use the type() function to figure out what class a variable or value belongs to. For example, type(" ") tells us that this is a string class. The only attribute in this case is the string value, but there are a bunch of methods associated with the class. We've seen the upper() method, which returns the string in all uppercase, as well as isnumeric() which returns a boolean telling us whether or not the string is a number. You can use the dir() function to print all the attributes and methods of an object. Each string is an instance of the string class, having the same methods of the parent class. Since the content of the string is different, the methods will return different values. You can also use the help() function on an object, which will return the documentation for the corresponding class. This will show all the methods for the class, along with parameters the methods receive, types of return values, and a description of the methods.

type, dir, contents is different (all attributes and methods of class
help: tell us how to use them (methods), say parameters and return type, when is optional they have between square brackets [parameter optional]
q to quit of documentation
Dot notation: lets you acess any of the abilities the object have (called methods) or information it might store (called attributes)
set or retrieve object attributes, call methods associated with the class.

def Apple:
  eat(proportion):
    self.qtd -= proportion
