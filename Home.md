# dev-space-talk
Talk about effective java book in dev space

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


