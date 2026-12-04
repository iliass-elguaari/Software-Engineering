# Software Design Patterns

**In one line:** a design pattern is a known, reusable solution to a problem that keeps coming up when you design classes. You don't copy code, you copy the idea.

## the map
| pattern | type | the problem it solves |
|---|---|---|
| [Singleton](#1-singleton-creational) | creational | there must be exactly **one** object of a class |
| [Factory](#2-factory-creational) | creational | the code that **uses** objects shouldn't care how they're **built** |
| [Adapter](#3-adapter-structural) | structural | two things with **incompatible interfaces** need to work together |
| [Facade](#4-facade-structural) | structural | a system is too **complicated** to use directly |
| [Proxy](#5-proxy-structural) | structural | you want to do something **before or after** a request reaches the real object |
| [Observer](#6-observer-behavioral) | behavioral | when one object changes, **many** others need to know |
| [Delegation](#7-delegation-behavioral) | behavioral | you want another class's method, but **inheritance doesn't fit** |
| [Immutable](#8-immutable) | | an object's state should **never change** after it's created |
| [Read-only](#9-read-only) | | only **some** classes are allowed to change an object |
| [Abstraction-Occurrence](#10-abstraction-occurrence) | | many things share most of their info, each has a few **unique details** |

The 3 types:
- **creational** = about how objects get created
- **structural** = about how classes are put together / wrapped
- **behavioral** = about how objects talk to each other

---

## 1. Singleton (creational)

**In one line:** only one instance of the class ever exists, and everyone gets to it through one access point.

- only one instance of its kind exists
- it provides a single point of access to it
- you **can't call `new`** on the class from outside (the constructor is private)

### example: one database for the whole app
Without singleton, each part of the app makes its own database object, so you end up with 3 of them (right side of my picture). With singleton, the database is created **once** and that same instance is given to every part of the application (left side).

### the code (from my page)
```java
public class Singleton {

    private static volatile Singleton instance;  // the one and only object
    private String data;

    private Singleton(String data) {             // private: nobody outside can do new Singleton(...)
        this.data = data;
    }

    public static Singleton getInstance(String data) {   // the single point of access
        if (instance == null) {                          // 1st check: skip the lock once it exists (fast)
            synchronized (Singleton.class) {             // only one thread at a time in here
                if (instance == null) {                  // 2nd check: another thread may have made it while we waited
                    instance = new Singleton(data);
                }
            }
        }
        return instance;
    }
}
```
How I read it:
- **private constructor** = that's the "can't call new" rule
- **static instance** = the object belongs to the class, so there is only one
- **`getInstance()`** = the only way in. First call creates it, every call after that returns the same one
- **checking `null` twice + `synchronized`** = so that if two threads call `getInstance()` at the same time, they don't both create one
- **`volatile`** = makes sure every thread sees the finished object, not a half-built one

```java
Singleton a = Singleton.getInstance("db");
Singleton b = Singleton.getInstance("other");
System.out.println(a == b);   // true, same object (and data is still "db")
```

### quick check
Why does the constructor have to be `private`?
(answer: if it were public, anyone could write `new Singleton(...)` and make a second instance, which breaks the whole point)

---

## 2. Factory (creational)

**In one line:** separate the code that **builds** a product from the code that **uses** it.

### example: burgers (from my page)
The customer just presses "Order". Which burger gets made depends on which restaurant you're at:
```java
Restaurant orientalResto = new OrientalRestaurant();
Burger orientalBurger = orientalResto.orderBurger();

Restaurant classicResto = new ClassicRestaurant();
Burger classicBurger = classicResto.orderBurger();
```
The code that orders never says `new OrientalBurger()`. The restaurant decides.

### the roles
| role | in the burger example |
|---|---|
| **Creator** (has `createProduct() : Product`) | `Restaurant` (the type of restaurant) |
| **ConcreteCreatorA / B** (override `createProduct()`) | `OrientalRestaurant`, `ClassicRestaurant` |
| **Product** (interface, `doStuff()`) | `Burger` |
| **ConcreteProductA / B** | the actual burgers that get created |

```java
abstract class Restaurant {                       // Creator
    abstract Burger createBurger();               // the factory method

    Burger orderBurger() {                        // uses the product, doesn't build it
        Burger b = createBurger();
        b.prepare();
        return b;
    }
}

class OrientalRestaurant extends Restaurant {    // ConcreteCreator
    Burger createBurger() { return new OrientalBurger(); }
}
```

### when should we use it?
- when you have **no idea** ahead of time what types of objects you'll need
- it makes it **easy to extend** the product construction code
- you can **add new products without breaking** existing code (new restaurant = new subclass, nothing else changes)

### quick check
You add a `VeganRestaurant`. Which classes do you have to change?
(answer: none of the old ones. You add `VeganRestaurant` and `VeganBurger`, and the ordering code keeps working)

---

## 3. Adapter (structural)

**In one line:** a middle class that lets two things with incompatible interfaces work together.

### example (from my page)
Our app has data in **XML**, but the 3rd-party library we're using only understands **JSON**. The adapter takes all the XML data and transforms it into JSON, making it compatible with the library.
```java
interface JsonSource { String getJson(); }        // what the library wants

class XmlFile {                                   // what we already have
    String readXml() { ... }
}

class XmlToJsonAdapter implements JsonSource {    // the adapter
    private XmlFile xml;
    XmlToJsonAdapter(XmlFile xml) { this.xml = xml; }

    public String getJson() {
        return convert(xml.readXml());            // calls the old class, translates the result
    }
}
```
Think of a travel plug adapter: the wall and your charger don't change, the adapter sits in between.

### quick check
Why not just rewrite `XmlFile` to output JSON?
(answer: you might not own that code, or other parts of the app still need XML. The adapter changes nothing that already works)

---

## 4. Facade (structural)

**In one line:** one simple class that hides a complicated system behind a few easy methods.

`Your App -> Facade -> [lots of complicated classes]`. The facade is the **one easy entrance**.

### example: watching a movie (from my page)
**The issue:** without a facade, every class that wants to "watch a movie" must repeat all the steps, in order:
```java
lights.dim();
screen.lower();
projector.on(); projector.setInput();
sound.on(); sound.setVolume(8);
```
**The fix:** a facade that knows all 4 and gives ONE easy method:
```java
class TheaterFacade {
    Lights l; Screen s; Projector p; Sound snd;   // it knows all 4

    void watchMovie() {                           // ONE easy method
        l.dim(); s.lower();
        p.on(); p.setInput();
        snd.on(); snd.setVolume(8);
    }
}
```
Now the app just calls `theater.watchMovie()`.

### quick check
Adapter vs facade, what's the difference?
(answer: an adapter **translates** one interface into another one that's expected. A facade **simplifies** many classes into one easy interface)

---

## 5. Proxy (structural)

**In one line:** a substitute for another object that controls access to it, so you can do something before or after the request reaches the real object.

### example: a proxy server (from my page)
Your computer, laptop and phone don't go straight to the internet, they go through a proxy server first. The proxy can do **caching, filtering, firewall, protection, privacy and security**, then pass the request on.

### the structure
- **Client** talks to a `ServiceInterface` (`doThis()`)
- **Service** is the real (heavyweight) object that does the work
- **Proxy** implements the same interface, keeps a `realService : Service`, and adds `extraOperation()`

Because both have `doThis()`, the client can't tell if it's talking to the proxy or the real thing.

```java
interface VideoDownloader { Video get(String url); }

class InternetDownloader implements VideoDownloader {   // the real Service (slow)
    public Video get(String url) { /* actually downloads it */ }
}

class CachingDownloader implements VideoDownloader {    // the Proxy
    private InternetDownloader realService = new InternetDownloader();
    private Map<String, Video> cache = new HashMap<>();

    public Video get(String url) {
        if (!cache.containsKey(url)) {                  // extra work BEFORE
            cache.put(url, realService.get(url));       // pass the call to the real one
        }
        return cache.get(url);
    }
}
```

### quick check
Why does the proxy implement the same interface as the real service?
(answer: so the client can use the proxy without changing its code. It just calls `get()` like before)

---

## 6. Observer (behavioral)

**In one line:** one thing changes, many things get told.

It notifies multiple objects (subscribers) about any events that happen to the object they're observing.

- **Observable** (the subject): keeps the **list** of observers and has **subscribe** and **notify**
- **Concrete Observer**: one of the objects on that list. When it gets notified it runs its **update**

How to spot it in code: look for 2 words, **notify** and **update**.

### example: a YouTube channel
```java
interface Observer { void update(String event); }

class Channel {                                   // the Observable
    private List<Observer> subscribers = new ArrayList<>();   // keeps the list

    void subscribe(Observer o) { subscribers.add(o); }

    void notifyAll(String event) {                // notify...
        for (Observer o : subscribers) {
            o.update(event);                      // ...and update
        }
    }

    void upload(String title) { notifyAll("new video: " + title); }
}

class Subscriber implements Observer {            // a Concrete Observer
    private String name;
    Subscriber(String name) { this.name = name; }
    public void update(String event) { System.out.println(name + " got: " + event); }
}
```
```java
Channel c = new Channel();
c.subscribe(new Subscriber("Sam"));
c.subscribe(new Subscriber("Lee"));
c.upload("Singleton in 5 min");
// Sam got: new video: Singleton in 5 min
// Lee got: new video: Singleton in 5 min
```

### quick check
A weather station updates the temperature, and a phone app, a website and a wall display all show the new value. Which one is the observable?
(answer: the weather station. The app, website and display are the observers)

---

## 7. Delegation (behavioral)

**In one line:** instead of inheriting a method, keep a reference to the class that has it and pass the call along.

**Issue it fixes:** your class needs something another class already has. You want to reuse that method, but inheritance doesn't fit because the **"is a" test fails**.

`Delegator ——> Delegate` (it's an **association**)
- **Delegator** = the class who needs the method
- **Delegate** = the class that has the method

The recipe:
1. A needs a method that B has
2. don't copy, don't inherit
3. in A, write a method that calls B's method

```java
class Printer {                                   // Delegate: has the method
    void print(String text) { System.out.println(text); }
}

class Report {                                    // Delegator: needs it
    private Printer printer = new Printer();      // the association

    void print() {
        printer.print("Report: ...");             // pass the call along
    }
}
```
A `Report` is not a `Printer` (the "is a" test fails), so `extends Printer` would be wrong.

### 4 patterns that wouldn't work without delegation (from my page)
| pattern | without delegation... |
|---|---|
| **Adapter** | the adapter would have to write the old class's code itself |
| **Facade** | all the package's work would have to be one giant class, with the code for all the methods implemented |
| **Proxy** | the proxy never passes the call to the heavyweight, so either it does all the work or it can't answer at all |
| **Factory** | the creation code would end up inside the framework, which is the opposite of what we want |

### quick check
`Car` needs `Engine`'s `start()` method. Inheritance or delegation?
(answer: delegation. A car **has** an engine, it isn't one, so `Car` keeps an `Engine` and its `start()` calls `engine.start()`)

---

## 8. Immutable

**In one line:** an object whose state never changes after it's created.

- only the **constructor** sets the attributes (`private final`, **no setters**)
- **getters** only read
- any "change" **returns a new object**

```java
public final class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) { this.x = x; this.y = y; }   // only place values are set

    public int getX() { return x; }                          // getters only read
    public int getY() { return y; }

    public Point withX(int newX) { return new Point(newX, y); }   // "change" = new object
}
```
`String` in Java works like this: `s.toUpperCase()` gives you a new string, `s` stays the same.

### quick check
`Point p = new Point(1, 2); p.withX(5);` What is `p.getX()` after?
(answer: still 1. `withX` returned a new `Point` that we didn't save)

---

## 9. Read-only

**In one line:** let "privileged" classes modify an object, and everyone else only read it.

**Solution:**
- make a **read-only interface** that lists only the getters
- have the real class `«Mutable»` implement it, with both getters and setters

```
«interface» ReadOnlyInterface        <——*  UnprivilegedClass   (only able to see/get, so to it the object
   getAttribute()                                               behaves like an immutable)
        △
        ┆ implements
«Mutable»                             <——*  Mutator            (can change the stored data by using setters)
   attribute «private»
   getAttribute()
   setAttribute()
```
```java
interface ReadOnlyAccount { double getBalance(); }

class Account implements ReadOnlyAccount {        // «Mutable»
    private double balance;
    public double getBalance() { return balance; }
    public void setBalance(double b) { balance = b; }
}

class Statement { ReadOnlyAccount acc; }          // unprivileged: can only call getBalance()
class Bank      { Account acc; }                  // privileged (Mutator): can call setBalance()
```

### quick check
Immutable vs read-only?
(answer: immutable = **nobody** can change it. Read-only = **some** classes (mutators) can, the others only see the getters)

---

## 10. Abstraction-Occurrence

**In one line:** when many things share most of their info but each has a few unique details, put the shared part in one class (abstraction) and the unique part in another (occurrence).

### example: movies (from my page)
```
MovieInfo  (abstraction)  1 ——— *  MovieViewing  (occurrence)
  title                               date
  director                            theatre
  duration                            time
  rating                              seatsAvailable
  genre
```
One movie has many showings. Without this, every showing would repeat the title, director, duration... and if the rating changed you'd have to fix it everywhere.

### quick check
A library has 5 copies of the same book. What's the abstraction and what's the occurrence?
(answer: the abstraction is the book's info (title, author, ISBN). Each copy (barcode, shelf, borrowed or not) is an occurrence)

---

## my handwritten pages
![Singleton](pages/singleton.jpg)
![Observer and Delegation](pages/observer-and-delegation.jpg)
![Adapter and Facade](pages/adapter-and-facade.jpg)
![Immutable and Read-only](pages/immutable-and-read-only.jpg)
![Proxy](pages/proxy.jpg)
![Factory and why delegation matters](pages/factory.jpg)
![Abstraction-Occurrence](pages/abstraction-occurrence.jpg)
