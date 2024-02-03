# XUnittestInCore Wiki

## Overview

The XUnittestInCore project is a .NET solution composed of three class libraries, a main API project, and a dedicated test project. This setup follows best practices for a modular and testable architecture.

### 1. Domain Class Library

The `Domain` library holds entities that represent the core business objects in the application. It serves as the foundation for the data layer.

### 2. Service Class Library

The `Service` library is responsible for handling the business logic of the application. It contains:

- **DTO (Data Transfer Objects):** Objects designed for transferring data between the API and service layer.
  
- **Mapping:** Utilizes extension methods for manual mapping between entities and DTOs.
  
- **Service Interface:** Defines the contract for the service layer.

- **Repository:** Defines the contract of repository layer.
  
- **Service Implementation:** Implements the service logic based on the defined interface.

### 3. Data Class Library

The `Data` library is focused on retrieving data from the database. It consists of:

- **Entity Configuration:** Configurations for entities to define their relationships and constraints.
  
- **Repository:** Handles the retrieval of data from the database.
  
- **Data Seeding:** Provides mechanisms for seeding initial data into the database.

### 4. Main API Project

The main API project exposes CRUD operations for client entities within its controllers. It acts as the entry point for interacting with the application.

### 5. Test Project

The test project is dedicated to testing the services in the application. It leverages the Moq library to set up mock behaviors for dependencies and performs both success and failure tests for the services.

## Project Dependencies

- The main project references the `Service` library, which in turn references the `Domain` and `Data` libraries.
- The repository interfaces are located in the `Service` layer, and the `Service` is responsible for utilizing these interfaces. Notably, the `Service` layer does not directly reference the `Data` library.

## Test Scenarios

The test project is designed to cover various scenarios for testing the services. It includes success and failure tests to ensure that the service layer behaves correctly under different conditions.

## How to Run Tests

1. Build the solution.
2. Navigate to the test project.
3. Run the tests using your preferred test runner.

## Mocking with Moq

Moq is utilized in the test project to set up mock behaviors for dependencies. This enables controlled testing of the service layer without relying on actual implementations of underlying components.
