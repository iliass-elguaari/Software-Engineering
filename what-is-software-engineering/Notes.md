# What is Software Engineering

**In one line:** software engineering is building software the organized way, so it solves the client's problem, on time and on budget, and can still be fixed and changed later.

Coding is only one part of it. The rest is figuring out what to build (requirements), planning how (design), checking it works (testing) and keeping it alive after (maintenance).

## who cares about the software (stakeholders)
- **users**: the people who actually use it every day
- **customers**: the people who pay for it (not always the users)
- **developers**: the people who build and maintain it
- **managers**: the people who run the project, time and money

Each one wants something different. Users want it easy, customers want it cheap and useful, developers want it easy to maintain, managers want it on time.

## what makes software "good" (quality attributes)
- **usability**: easy to learn and use
- **efficiency**: doesn't waste time, memory or battery
- **reliability**: does what it should without crashing
- **maintainability**: easy to fix and change
- **reusability**: parts can be used again in other systems

You can't max out all of them, they pull against each other. Making something super efficient can make the code harder to maintain.

**Over-engineering**: adding more than the client needs (extra features, extra layers "just in case"). It costs time and makes it harder to change.

## why software is different from other engineering
- it's **intangible**, you can't touch it, so it's hard to see how far along it is
- it's easy to change, so people change it a lot, and that's where bugs come in
- it **deteriorates**: it doesn't wear out like a bridge, but every change made without care makes the design messier

## types of projects
- **corrective**: fixing bugs
- **adaptive**: changing it so it keeps working when the environment changes (new OS, new database)
- **enhancement**: adding new features
- **re-engineering**: cleaning up the inside so it's easier to maintain, same behaviour
- **green-field**: brand new project from scratch (rare, most work is on existing systems)

## example
A food delivery app:
- users = people ordering food, customers = the restaurant chain paying for it
- bug where the total shows the wrong tax -> corrective
- Apple releases a new iOS and the map breaks -> adaptive
- adding "schedule an order for later" -> enhancement

## quick check
A company asks you to make their old app work with a new payment provider, no new features. Which type of project is that?
(answer: adaptive)

## my handwritten pages
![Definition and stakeholders](pages/definition-and-stakeholders.jpg)
![Quality and project types](pages/quality-and-project-types.jpg)
![Software is different](pages/software-is-different.jpg)
