title:: Python Design Patterns and Django Best Practices
type:: docs
domain:: [[Programming/Python]]
topic:: [[Design Patterns]]
engagement:: read
complexity:: intermediate
size:: medium
medium:: docs
prerequisites:: [[Python]]
concepts:: [[Design Patterns]], [[State Machines]], [[WSGI]], [[Django Migrations]], [[Factory Pattern]], [[Observer Pattern]]
tags:: patterns, python, django
source:: /private/tmp/patterns.md
ingested:: [[2026-07-09]]
state:: collected

## Summary
Design patterns applied to Python: factory, observer, strategy, state machines (FSM), decorator. Django-specific patterns: WSGI internals, zero-downtime migrations, cached_property, and deployment with Fabric. Understanding how Django serves requests from WSGI to response.

## Key Takeaways
- WSGI is the interface between Python web apps and servers — understanding it demystifies Django's request lifecycle
- Finite state machines formalize complex business logic that would otherwise be spaghetti if/else chains
- Zero-downtime migrations require splitting schema changes from data changes across multiple deploys

## Prerequisites
- [[Python]]

## Notes

## Learnings
- 2026-12-22 · A model field named after one provider (onextel_pending_call_threshold) is the kind of migration reviewers push back on: every new provider means another column, migration and code branch, so put the threshold on the provider or account model, or in a small (config, provider, threshold) table. Field validators like MinValueValidator only run in forms and admin, not on .save(), .update() or bulk_create(), so a bad value can still get in; enforce it with a CheckConstraint, and fall back with 'is not None' rather than 'or' so a real value isn't mistaken for blank.
