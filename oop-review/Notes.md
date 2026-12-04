# Object-Oriented Programming Review

**In one line:** instead of writing a list of steps (procedural), you model the program as objects that hold their own data and know how to act on it.

## class vs object
- **class** = the template (the blueprint). `Dog` describes what every dog has and does
- **object** = an instance made from that template. `rex` and `max` are two different dogs
- **attribute / field** = a variable inside a class (`name`, `age`)
- **method** = code inside a class that you call (`getName()`, `bark()`)
- **operation** = the general action (like "make sound"), and each class gives its own method for it

## inheritance
- a subclass **extends** a superclass and gets its fields and methods (`Dog extends Animal`)
- use the **"is-a" rule**: only inherit if "a Dog is an Animal" makes sense. "a Car is an Engine" doesn't, so no
- **private** stuff is not inherited directly (the child can't touch it, it goes through getters)
- constructors: the **parent's constructor runs first**, then the child's

## overriding and polymorphism
- **overriding**: the subclass writes its own version of a method it inherited
- **polymorphism**: one call, `a.makeSound()`, and each object answers its own way, no `if` needed
- **dynamic binding**: Java decides *while running* which version to call, based on the real object, not the variable's type

```java
Animal a = new Dog();
a.makeSound();   // "Woof", Java looks at the real object (Dog), not the type (Animal)
```

## abstract classes and interfaces
- **abstract class**: can't create objects from it, it's only there to be extended. Can have normal methods and **abstract methods** (no body, the child must write them)
- **interface**: only a list of methods a class promises to have. A class can implement many interfaces but extend only one class

```java
abstract class Shape {
    abstract double area();          // every shape must say how
}
class Circle extends Shape {
    double r;
    double area() { return Math.PI * r * r; }
}
```

## the big four in plain words
- **abstraction**: a simpler model of something complex
- **encapsulation**: hiding the details inside the class (private fields, public methods)
- **modularity**: splitting code into classes and methods
- **information hiding**: other classes only know what they need to

## quick check
`Animal a = new Cat(); a.makeSound();` and Cat overrides makeSound. Which version runs and why?
(answer: Cat's, because of dynamic binding, Java uses the real object)

## my handwritten pages
![Classes and objects](pages/classes-and-objects.jpg)
![Polymorphism and inheritance](pages/polymorphism-and-inheritance.jpg)
![Abstract classes and interfaces](pages/abstract-classes-and-interfaces.jpg)
