# UML Class Diagrams

**In one line:** UML is a standard way to draw object-oriented software, and a class diagram is the blueprint: which classes exist, what they hold, what they do and how they're connected.

## one class = a box with 3 parts
```
+-------------------+
| Animal            |   <- class name
+-------------------+
| - name : String   |   <- attributes (fields)
| - age : int       |
+-------------------+
| + eat()           |   <- operations (methods)
| + getName():String|
+-------------------+
```

## visibility (the symbol in front)
- `-` **private**: only this class can use it
- `+` **public**: any class can use it
- `#` **protected**: this class and its subclasses
- `~` **package**: any class in the same package

## lines between classes
- **association** (plain line): the classes are linked, like Student — Course
- **generalization** (line with a hollow triangle ▷ pointing to the parent): inheritance, "is-a". Tortoise ▷ Animal
- **aggregation** (hollow diamond ◇) and **composition** (filled diamond ◆): "has-a" relationships, see [associations](../associations/Notes.md)
- abstract class: name in *italics* or `<<abstract>>`

## multiplicity (how many)
Written at each end of a line:
- `1` exactly one
- `0..1` zero or one
- `*` or `0..*` any number
- `1..*` at least one
- `2..4` a specific range

Read it from one class, looking at the number on the *other* end:
- Person `1` —— `0..*` Car: a person owns 0 or more cars, each car has exactly 1 owner
- Person `1` —— `0..1` Passport: a person has at most one passport
- Route `1..*` —— `0..*` Stop: a route has many stops, a stop can be on many routes

## example: a zoo
- `Animal` is abstract, with `name`, `id`, `age`
- `Tortoise`, `Otter`, `SlowLoris` extend Animal (triangles)
- a `Group` (enclosure) holds animals with a hollow diamond, the animals still exist if the group is removed
- a `VisitorCentre` owns its `Lobby` and `Bathrooms` with filled diamonds, delete the centre and they're gone too

## quick check
Teacher —— Course. A teacher teaches 1 to 3 courses, each course has exactly one teacher. What multiplicities go at each end?
(answer: `1` next to Teacher, `1..3` next to Course)

## my handwritten pages
![Class diagram basics](pages/class-diagram-basics.jpg)
![Zoo example](pages/zoo-example.jpg)
![Multiplicity examples](pages/multiplicity-examples.jpg)
