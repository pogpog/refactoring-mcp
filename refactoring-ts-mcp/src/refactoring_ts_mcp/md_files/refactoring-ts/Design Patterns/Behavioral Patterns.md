---
tags: [design-patterns]
---

# Behavioral Patterns

These patterns are concerned with algorithms and the assignment of responsibilities between objects.

- [Chain of Responsibility](Chain%20of%20Responsibility.md) — Lets you pass requests along a chain of handlers. Upon receiving a request, each handler decides either to process the request or to pass it to the next handler in the chain. ([example](Chain%20of%20Responsibility/TypeScript/Example.md))
- [Command](Command.md) — Turns a request into a stand-alone object that contains all information about the request. This transformation lets you pass requests as a method arguments, delay or queue a request's execution, and support undoable operations. ([example](Command/TypeScript/Example.md))
- [Iterator](Iterator.md) — Lets you traverse elements of a collection without exposing its underlying representation (list, stack, tree, etc.). ([example](Iterator/TypeScript/Example.md))
- [Mediator](Mediator.md) — Lets you reduce chaotic dependencies between objects. The pattern restricts direct communications between the objects and forces them to collaborate only via a mediator object. ([example](Mediator/TypeScript/Example.md))
- [Memento](Memento.md) — Lets you save and restore the previous state of an object without revealing the details of its implementation. ([example](Memento/TypeScript/Example.md))
- [Observer](Observer.md) — Lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they're observing. ([example](Observer/TypeScript/Example.md))
- [State](State.md) — Lets an object alter its behavior when its internal state changes. It appears as if the object changed its class. ([example](State/TypeScript/Example.md))
- [Strategy](Strategy.md) — Lets you define a family of algorithms, put each of them into a separate class, and make their objects interchangeable. ([example](Strategy/TypeScript/Example.md))
- [Template Method](Template%20Method.md) — Defines the skeleton of an algorithm in the superclass but lets subclasses override specific steps of the algorithm without changing its structure. ([example](Template%20Method/TypeScript/Example.md))
- [Visitor](Visitor.md) — Lets you separate algorithms from the objects on which they operate. ([example](Visitor/TypeScript/Example.md))
