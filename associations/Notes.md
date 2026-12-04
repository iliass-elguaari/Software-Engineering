# Aggregation, Composition and Special Associations

**In one line:** both aggregation and composition mean "this class *has* those objects". The difference is whether the parts can live without the whole.

## composition ◆ (filled diamond)
- the whole **owns** the parts, the parts can't exist without it
- the whole creates them itself, delete the whole and the parts die with it
- house and rooms, the visitor centre and its lobby

```python
class Company:
    def __init__(self):
        self.employees = []          # the Company makes its own list
    def add_employee(self, e):
        self.employees.append(e)
```

## aggregation ◇ (hollow diamond)
- the whole only **uses / groups** the parts, they can live on their own
- the parts are made outside and passed in
- a team and its players, a zoo group and its animals

```python
employees = []                       # list made outside (in main)
company   = Company(employees)       # passed in, not created inside
reporting = Reporting(employees)     # the same list is shared

# delete company -> the employees list still exists, reporting still has it
```

**easy test:** if you delete the whole, do the parts disappear? yes -> composition, no -> aggregation.
The diamond always goes on the side of the **whole**.

## reflexive association
- a class linked **to itself**
- a Person (teacher role) examines 20 Persons (student role)
- an Employee manages other Employees
- you draw the line from the class back to the same class and label the two ends with the roles

## association class
- when the **link itself** has data
- Teacher `1` —— `20` Student, and each "examines" link has a `copy` and `marks`
- those don't belong to the Teacher or the Student, they belong to the pair, so they go in an `Examines` class hanging off the line with a dashed line
- another example: Student —— Course with a `grade` on the link (an Enrollment)

## quick check
A `Car` has 4 `Wheel`s, but wheels get swapped between cars at the garage. Composition or aggregation?
(answer: aggregation, the wheels exist on their own and move between cars)

## my handwritten pages
![Composition vs aggregation](pages/composition-vs-aggregation.jpg)
![Reflexive and association class](pages/reflexive-and-association-class.jpg)
