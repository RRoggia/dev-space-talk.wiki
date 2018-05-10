# dev-space-talk
Talk about effective java book in dev space.

All the content here was extracted from the book Effective Java 3rd edition.

# Strategies for creating objects

### 1. Consider Factory methods instead of constructors
1. The most common way to create objects is to provide a public Constructor for the client class instantiate it.
2. Another possibility is to provide a Factory method instead of or in addition of the Constructor method.
3. Factory methods have names:
* The Factory method can be more readable since it can describe the returning object. Example, the `BigInteger(int, int, Random)` did not express that the method returns a probable prime. A `BigInteger.probablePrime(int, int, Random)` would been better expressed.
* The Class can also provide multiple Factory methods with different names and the same signature, which is not possible with Constructors.
* To make it possible, programmers change the parameters order, so they can **overload** the method. This requires others that want to use their classes to rely on the documentation.

4. Factory methods do not need to create a new instance
* Avoid creating unnecessary objects. It can greatly improve performance if equivalent objects are requested often, especially if they are expensive to create.
* It allows the Flyweight design pattern (shared objects that can be used in multiple contexts of the code simultaneously).
* It could be used as a Singleton design pattern as well
* This allows the class to maintain strict control over what instances exist at any time. 
* Instance control allow the usage of `==` instead of `equals()`.

5. You can return an object of any subtype of your returning type
* Because the static factory method determines a return type, any sub-class of this type can be returned.
* EnumSet example
````java
...
if (universe.length <= 64)
    return new RegularEnumSet<>(elementType, universe);
else
    return new JumboEnumSet<>(elementType, universe);
...
````

### 2. Consider a Builder when faced with a constructor with many parameters
1. Both constructors and static factory methods do not scale well with a large number of parameters.
2. The telescoping constructor pattern, provides a constructor with only the required parameters, another with a single optional, and so on...
* Allows immutability
* A lot of irrelevant code is generated.
* This solution does not scale well.
* The client code are hard to read.
* Clients may require others combinations of parameters different of the provided.

3. The Java Bean pattern, you use a parameterless constructor method and uses the setters to create it.
* Because its creation split across multiples calls it allows an inconsistent state partway its construction.
* It also removes the possibility to make the class immutable, since it requires the setter methods.

4. The builder pattern, the client code gets a builder object and uses it to determine the required parameters, once the parameters are chosen the object is created.
* Client code is much easier to read.
* Avoid inconsistency and allows immutability.
* Can be used with class hierarchies.

# Strategies for improving readability

### 24. Favor static member classes over non static
* A _nested class_ is a class defined within another class. A nested class should exist only to serve its enclosing class.
* There are four types of nested classes: _static member classes_, _non static member classes_, _anonymous classes_ and _local classes_.

Static Member class
* _static member class_ has access to all of the enclosing's class member.
* it is static member of its enclosing class and obeys the same accessibility rules.
* Only useful only in conjunction with its outer class.
* It is a way of logically grouping classes that are only used in one place
* It increases encapsulation

Nonstatic Member class
* _static member class_ and _nonstatic member class_ differ on the `static` in their declaration.
* Each instance of a _nonstatic member class_ is associated with an enclosing instance of its containing class.
* you can obtain a reference to the enclosing instance using the `qualified this` construct.
* Can be used to implement unrelated classes. e.g. check `ArrayList<>().iterator()` implementation.

Static Member class vs Nonstatic Member class
* if you declare a member class that does not require access to an enclosing instance, always put the _static_ modifier in its declaration
* Otherwise, you'll be adding an extra hidden reference to the enclosing class

Anonymous class
* It is not a member of its enclosing class.
* It is instantiated and declared at point of use. Which means its more difficult to make it reusable.
* Can have enclosing scope only if they are not in a static context.
* If their definition is big, it will harm the readability.
* With the addition of lambas in java 8, prefer lambas rather than anonymous classes.

Summary
* If the nested class needs to be visible outside of a single method or it is too long to fit comfortably the inside a method, use a _member class_.
* If each instance of a _member class_ needs reference to the enclosing class use the _nonstatic member class_ otherwise make it _static_.
* If the class belongs inside a method and you need to create an instance only in one location and no other preexisting type exists create an _anonymous class_. Otherwise, make it _local class_.

### 42. Prefer lambdas to anonymous classes
* Historically, interfaces with a single abstract method were used as _function types_. 
* Their instances, known as _function objects_, represents functions or actions and java primary way to create it was through _anonymous classes_.
* An example of usage is with the strategy pattern.
* The verbosity of anonymous classes made functional programming in java an unappealing prospect.
* In Java 8, classes with a single abstract method are considered functional interfaces.
* Lambdas are similar to anonymous classes, but far more concise.
* Usage of _type inference_ to determine the parameters type and return value.
* Lambdas lack names and documentation, if a computation isn't self-explanatory or exceeds few lines, don't put it in a lamba.

### Item 43: Prefer method references to lambda
* The primary advantage of lambas over anonymous classes is that they are more succinct.
* Although there are cases where the lamba parameters don't add much to the expression. To remove such boilerplate, you can benefit of the method reference. 
* As of Java 8, you can send method reference of static methods to achieve the same behavior of lambdas.
* It usually results in a shorter and cleaner code.





