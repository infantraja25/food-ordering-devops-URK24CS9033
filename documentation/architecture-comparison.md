# Choosing an architecture for Foodie

| Criterion | Monolithic application | Microservices |
|---|---|---|
| Structure | One Flask application contains all modules and uses a shared database. | Separate business services communicate through APIs or events and own their data. |
| Deployment | A menu change requires releasing the entire application. | A compatible menu change can ship on its own. |
| Scaling | Replicate the whole application, even if only browsing is busy. | Add replicas to the Menu service without adding Payment instances. |
| Fault isolation | A process crash can interrupt cart and checkout together. | Timeouts and queues can limit the impact of a notification failure. |
| Development complexity | Local debugging and a single database transaction simplify checkout. | Network failures, duplicated messages and cross-service tracing need explicit handling. |
| Technology flexibility | Modules usually share a runtime and dependency versions. | Each service can choose suitable tools, at the cost of more maintenance. |

## Recommendation

I would start the campus service as a modular monolith because one small team can test and release it together. A single transaction can save the order and its items consistently. If lunch traffic makes menu browsing slow, I would measure the bottleneck and extract the menu first, keeping checkout together until there is a clear reason to split it.
