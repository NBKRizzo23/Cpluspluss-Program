# The Gaming Room · Cross-platform software design

**Jamir Nelson** · CS 230 · Southern New Hampshire University


The client wants to expand an Android game to a browser-based service. The central design problem is keeping games, teams and players consistent when requests arrive from different devices.

[Read the software design document](CS%20230%20Project%20Three%20%20Software%20Design%20.docx) · [Design reflection](docs/Reflection.md)

## How the proposed service works

A game contains teams, and each team contains players. A shared game service coordinates creation and lookup. The domain model places common identity fields in a base entity so each type can focus on its own behavior.

| Decision | Reason | Tradeoff |
|---|---|---|
| Browser client | Reach desktop and mobile users with a common interface | Layout and input still need device testing |
| Singleton game service | Give callers one place to look up existing names | The instance is local to one running process |
| Iterator-based lookup | Keep collection traversal separate from callers | Checking every entry grows more expensive as the collection grows |

## Where the design would change at scale

Two server instances could each accept the same name before either sees the other request. For a distributed version, I would enforce uniqueness in shared storage and return a clear conflict message to the second caller. This is the first constraint I would revisit before scaling the service.

The report compares hosting platforms and describes the proposed architecture. The deliverable is a design study.
