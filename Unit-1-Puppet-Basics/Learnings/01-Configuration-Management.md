# Configuration Management

Configuration management is the process of maintaining a system in a known and required state. It includes installing packages, creating users, managing files, configuring services and keeping settings consistent across machines.

## Why is it needed?
- Repeating the same manual setup on many servers takes time.
- Manual changes can be missed or applied differently.
- A documented configuration can be reused.
- The system can be brought back to the required state after unwanted changes.

## Push and pull models

| Model | Working |
|---|---|
| Push | A central machine sends configuration or commands to target machines. |
| Pull | Each managed machine periodically contacts a central server and requests its configuration. |

A push model is useful when an operator wants to trigger changes centrally. A pull model allows agents to check for updates on their own schedule.

## Declarative and imperative approach
- **Imperative:** describe the steps to perform.
- **Declarative:** describe the final state required; the tool works out what changes are needed.

Puppet mainly uses a declarative model.
