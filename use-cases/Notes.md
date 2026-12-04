# Use Cases

**In one line:** a use case is one thing a user wants to get done with the system, described from their side, not the code's side.

## the pieces of a use case diagram
- **actor** (stick figure): a role that uses the system. It's a role, not a person, the same person can be a Customer one day and a Technician the next
- **use case** (oval): one goal the actor wants ("Withdraw cash")
- **system boundary** (box): what's inside the system. Actors are always outside
- **line**: this actor takes part in this use case

## example: ATM
- actor **Customer** -> Withdraw cash, Check balance, Deposit cheque
- actor **Technician** -> Refill cash
- all four ovals are inside the "ATM system" box

## writing one out
A use case is usually also written as steps:

**Withdraw cash**
- actor: Customer
- goal: get money out of their account
- steps:
  1. customer inserts card and enters PIN
  2. system checks the PIN
  3. customer picks an amount
  4. system checks the balance, gives the cash and the card back
- what if: wrong PIN 3 times -> the card is kept

## tips
- name it as a goal with a verb ("Check balance", not "Balance screen")
- one use case = one goal, if it's getting long, split it
- they come straight out of the functional requirements

## quick check
In a library system, is "Librarian" an actor or a use case? What about "Return book"?
(answer: Librarian is an actor (a role), Return book is a use case (a goal))

## my handwritten page
![ATM use case](pages/atm-use-case.jpg)
