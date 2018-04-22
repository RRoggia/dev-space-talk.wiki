# dev-space-talk
Talk about effective java book in dev space

# Strategies for creating objects

### 1. Consider Factory methods instead of constructors
1. Commit 8ef3e77 - The most common way to create objects is to provide a public Constructor for the client class instantiate it.
2. Commit 24680c1 - Another possibility is to provide a Factory method instead of or in addition of the Constructor method.
3. Commit e502faf - Factory methods have names:
* The Factory method can be more readable since it can describe the returning object. Example, the `BigInteger(int, int, Random)` did not express that the method returns a probable prime. A `BigInteger.probablePrime(int, int, Random)` would been better expressed.
* The Class can also provide multiple Factory methods with different names and the same signature, which is not possible with Constructors.
* To make it possible, programmers change the parameters order, so they can **overload** the method. This requires others that want to use their classes to rely on the documentation.

4. Co
