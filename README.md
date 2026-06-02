# Hotel Booking Management System

## Overview

Hotel Booking Management System is a Java-based application designed to manage hotel reservations, room availability, customer information, and booking operations.

The project demonstrates the implementation of object-oriented programming principles, database integration, software architecture design, and design patterns within a real-world hospitality management scenario.

The system provides an organized structure for managing hotels, rooms, bookings, users, and customer interactions through a layered architecture.

## Key Features

* Hotel management
* Room management
* Customer registration
* User authentication and authorization
* Booking management
* Room categorization
* Reservation tracking
* Database integration with PostgreSQL
* Role-based user system
* Input validation and data verification

## System Components

### User Management

Supports different user roles and permissions.

Implemented roles:

* Administrator
* Regular User
* Customer

### Hotel Management

Allows creation and management of hotels and hotel information.

### Room Management

Supports multiple room types:

* Standard Room
* Deluxe Room
* Suite Room

### Booking System

Users can:

* Browse available rooms
* Create reservations
* View booking details
* Manage booking records

### Database Layer

The project uses PostgreSQL for persistent data storage and includes:

* Database connection management
* Data validation
* CRUD operations
* Repository architecture

## Design Patterns Implemented

### Factory Pattern

Used for creating booking and order-related objects while reducing object creation complexity.

### Builder Pattern

Used for flexible construction of user objects and user profiles.

### MVC Architecture

The application follows the Model-View-Controller design approach:

* Models – Business entities
* Controllers – Business logic
* Database Layer – Data management

This architecture improves maintainability and scalability.

## Technologies Used

* Java
* PostgreSQL
* JDBC
* Object-Oriented Programming (OOP)
* MVC Architecture
* Design Patterns

## Project Structure

* `controllers/` – Application business logic
* `models/` – Core entities and domain classes
* `repositories/` – Database access layer
* `data/` – Database connection and validation
* `main/` – Application entry point
* `interfaces/` – Abstraction layer

## Learning Outcomes

Through this project, I gained practical experience in:

* Backend software development
* Database design and integration
* SQL and PostgreSQL
* MVC software architecture
* Design pattern implementation
* Object-oriented system design
* Layered application development

## Future Improvements

* Graphical User Interface (GUI)
* REST API integration
* Online payment functionality
* Advanced room search filters
* Booking analytics dashboard
* Cloud database deployment
* Email notification system


