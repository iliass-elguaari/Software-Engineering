# Object Diagrams

**In one line:** a class diagram is the blueprint, an object diagram is a snapshot of real objects in the system at one moment.

## how it's different
| class diagram | object diagram |
|---|---|
| shows **classes** | shows **objects** (instances) |
| `Account` | `acc1 : Account` (underlined) |
| attribute types: `balance : double` | actual values: `balance = 1000.0` |
| multiplicities (`0..*`) | real links between specific objects |
| always true | only true at that moment |

## example: a bank
Class diagram: `Customer 1 —— 0..* BankAccount`, and `SavingsAccount` extends `BankAccount`.

Object diagram at one moment:
```
alice : Customer            sav1 : SavingsAccount
name = "Alice"     ———————  accountId = 123
                            balance = 1000.0
                            interest = 0.04
```
- the object name is written `objectName : ClassName`
- you only show the values that matter for what you're explaining

## why use one
- to check that the class diagram makes sense with real data
- to explain a tricky situation (who points to whom right now)
- to show a test case

## quick check
In a class diagram you have `Student 0..* —— 1..* Course`. Can an object diagram show one student with zero courses?
(answer: no, every student must have at least 1 course, so that snapshot would break the rule)

## my handwritten page
![Object diagram](pages/object-diagram.jpg)
