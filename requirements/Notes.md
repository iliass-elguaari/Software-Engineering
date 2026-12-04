# Domain Analysis and Requirements

**In one line:** before building anything, learn the client's world (domain analysis), then write down exactly what the system must do (requirements).

## domain analysis
- the **domain** = the general field of business or technology the clients work in (banking, hospitals, airlines...)
- **domain analysis** = the software engineer learning about that field to understand the problem better
- why bother:
  - **faster development**: you understand what they're talking about
  - **better system**: you don't miss important stuff
  - **anticipation of extensions**: you can guess what they'll want next
- a domain analysis document usually has: quick summary, glossary, general knowledge, customers and users, the environment, how tasks are done now, competing software, similarities to other domains

## where you start (types of projects)
| | requirements still need to be figured out | client already wrote the requirements |
|---|---|---|
| **new (green-field)** | A | B |
| **evolving an existing system** | C | D |

Evolving an existing system is usually easier, there's already something to look at.

## what's a requirement
A statement describing either:
1. what the system **must do**, or
2. a **constraint** (restriction) on how it's built

Either way it has to help solve the customer's problem.

## the 4 types of requirements
- **functional**: what the system should do ("the user can reset their password by email")
- **quality**: how well it does it, measurable ("a search returns results in under 2 seconds")
- **platform**: the environment and technology ("must run on Android 12+", "must use PostgreSQL")
- **process**: about the project itself ("must be delivered by April", "must be built with Agile")

## example
An online bookstore:
- "a customer can add a book to their cart" -> functional
- "the site handles 1,000 users at the same time" -> quality
- "it runs on the company's existing Linux servers" -> platform
- "the first version is ready in 3 months" -> process

## quick check
"Passwords must be stored encrypted." Which type?
(answer: quality, it's a constraint on how well (securely) the system does its job, not a new feature)

## my handwritten pages
![Domain analysis](pages/domain-analysis.jpg)
![Types of requirements](pages/types-of-requirements.jpg)
