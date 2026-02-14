
# fc-node-clean-arch

Project for studying Clean Architecture principles in Node.js with TypeScript.

## Purpose
This repository aims to demonstrate, in a practical way, the main concepts of Clean Architecture applied to a Node.js project using TypeScript.

## Main concepts covered
- Separation of concerns between domain, use cases, and infrastructure
- Entities, Value Objects, and Aggregates
- Repositories and Services
- Dependency inversion and interface-driven design
- Testable and maintainable code structure

## Project structure
The project is organized into folders that reflect Clean Architecture layers and business contexts (Customer, Product, Checkout):

- `src/domain`: Domain layer, with entities, events, repositories, services, value objects, and validators.
- `src/usecase`: Application/use case layer, with business logic for creating, updating, listing, and finding entities.
- `src/infrastructure`: Infrastructure layer, with API, persistence, and integration implementations (e.g., Sequelize, Express).

## How to run
1. Install dependencies:
	```bash
	npm install
	```
2. Run the tests:
	```bash
	npm test
	```

## Notes
This project is intended for educational purposes and experimentation with Clean Architecture concepts.
# fc-node-clean-arch
