# Foodie | Online food ordering

**Infant Raja G · URK24CS9033 · 24CS2018 DevOps · Batch 5**

## Module 1 | Architecture design

A customer orders a ₹20 masala tea from Campus Cafe. The designs below show how to take that order, record its payment and tell the customer when it arrives.

| Activity | Work |
|---|---|
| 1 | [Problem, users, features and stack](documentation/problem-statement.md) |
| 2 | This Git repository keeps the design documents and version history together. |
| 3 | [DevOps workflow](diagrams/devops-workflow.png) |
| 4 | [Monolithic application](diagrams/monolithic-architecture.png) |
| 5 | [Microservices design](diagrams/microservices-architecture.png) |
| 6 | [API gateway and engineering practices](documentation/api-gateway-and-practices.md) |
| 7 | [Comparison and recommendation](documentation/architecture-comparison.md) |

The PNG diagrams have editable .drawio counterparts in the same directory. Open them in diagrams.net using File → Open From → Device.

## How a change reaches customers

A developer changes the price calculation, commits the source and pushes it to GitHub. Continuous integration builds the revision and tests cases such as two teas totalling ₹40. A passing build produces a versioned package. Continuous delivery keeps this package ready for approval. Continuous deployment releases it automatically after checks pass. In production the team monitors errors and can restore the previous package if checkout fails.

## How the designs differ

A feature is an action a customer or staff member can perform. A service is a separately deployed program responsible for a business capability. For example, order tracking combines order and delivery information. It does not need a separate service for every screen. These diagrams describe proposed architectures for the platform.
