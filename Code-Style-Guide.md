# Code Style Guide

Code in this repository should comply with [Microsoft's Style Guide](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions) and with the rules described below.
Note that this document is still incomplete and we'll update it whenever we can.

# First rule: No rule is absolute
No rule (or convention) is absolute. The programmer should not contort himself writing over-engineered solutions just to comply with these rules. Sometimes it's okay to bend (or completely ignore) a rule in favor of readability, code elegance or even performance.    
Most of times, however, it's possible to comply with the rules _and_ write a elegant and performant code.
If you elect to ignore a rule, [document why](https://www.youtube.com/watch?v=ywkzQTGkPFg).

# Immutability is cool
Classes and struct should be immutable. Exposed data (fields) should be ```readonly```.
We are not saying `externally immutable' (public getter methods and private setter methods wrapping mutable fields); we mean actually immutable.

Mutable collections (arrays, lists, whatever) should be wrapped by `readonly containers', like the ReadOnlyArray, IReadOnlyCollection, etc.

## Rationale
Immutable objects are easier to reason about.
Immutable objects are inherently thread safe.
...

Read suggestions:
http://codebetter.com/patricksmacchia/2008/01/13/immutable-types-understand-them-and-use-them/
http://enterprisecraftsmanship.com/2015/03/02/functional-c-immutability/
## Special cases
Sometimes the cost of making a class completely immutable is too great and the class can / should be mutable. For instance, a player's character health is a value that can change very often.
It would be prohibitively expensive to create a new instance of a player character whenever his life changed; it's reasonable to make the fields associated with it's health mutable. Other fields should remain immutable.

# Avoid nulls
Don't return nulls.
Don't accept nulls.
...

## Rationale
...
    
## Special Cases
[try-pattern](https://startbigthinksmall.wordpress.com/2011/05/12/the-trycan-pattern/)
...

# Naming Convetions
...

# Inheritance and Interfaces 
...
