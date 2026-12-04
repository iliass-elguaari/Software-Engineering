# Software Design Patterns

**In one line:** a design pattern is a known, reusable solution to a problem that keeps coming up when you design classes. You don't copy code, you copy the idea.

So far I have two:
| pattern | type | the problem it solves |
|---|---|---|
| Singleton | creational (how objects get created) | there must be exactly **one** object of a class |
| Observer | behavioral (how objects talk to each other) | when one object changes, **many** others need to know |

---

## 1. Singleton (creational)

**In one line:** only one instance of the class ever exists, and everyone gets to it through one access point.

- only one instance of its kind exists
- it provides a single point of access to it
- you **can't call `new`** on the class from outside (the constructor is private)

### example: one database connection for the whole app
Without singleton, each part of the app makes its own database object, so you end up with 3 connections (right side of my picture). With singleton, the database is created **once** and that same instance is given to every part of the application (left side).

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

Using it:
```java
Singleton a = Singleton.getInstance("db");
Singleton b = Singleton.getInstance("other");
System.out.println(a == b);   // true, same object (and data is still "db")
```

### quick check
Why does the constructor have to be `private`?
(answer: if it were public, anyone could write `new Singleton(...)` and make a second instance, which breaks the whole point)

---

## 2. Observer (behavioral)

**In one line:** one thing changes, many things get told.

It notifies multiple objects (subscribers) about any events that happen to the object they're observing.

The two roles:
- **Observable** (the subject): keeps the **list** of observers and has **subscribe** and **notify**
- **Concrete Observer**: one of the objects on that list. When it gets notified it runs its **update**

How to spot it in code: look for 2 words, **notify** and **update**.

### example: a YouTube channel
The channel is the observable, subscribers are the observers. When a video is uploaded, the channel goes through its list and tells everyone.
```java
interface Observer {
    void update(String event);
}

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

    public void update(String event) {
        System.out.println(name + " got: " + event);
    }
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
The channel doesn't need to know who the subscribers are or what they do with the news, it just calls `update` on everyone in the list.

### quick check
A weather station updates the temperature, and a phone app, a website and a wall display all show the new value. Which one is the observable and which are the observers?
(answer: the weather station is the observable; the app, the website and the display are the observers that get `update` called on them)

---

## singleton vs observer in one look
| | Singleton | Observer |
|---|---|---|
| type | creational | behavioral |
| how many objects | exactly 1 | 1 observable, many observers |
| key words in code | `private` constructor, `getInstance()` | `subscribe`, `notify`, `update` |

## my pages
![Singleton](pages/singleton.jpg)
![Observer](pages/observer.jpg)
