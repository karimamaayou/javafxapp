# JavaFX Desktop Management Application

A desktop application developed in **Java and JavaFX** to manage clients, service providers, and reservations through a graphical user interface connected to a MySQL database.

The application provides management tools, a dashboard with data visualizations, reservation tracking, and historical records.

## Features

### 🔐 Authentication

- User login interface.
- Password hashing using BCrypt.
- Password modification.

### 👥 Client Management

- Add, edit, and delete client records.
- Display client information.
- Search and browse client records.

### 🧑‍💼 Service Provider Management

- Add, edit, and delete service providers.
- Manage professional information, including occupation, city, contact details, description, and pricing.
- Manage provider availability.

### 📅 Reservation Management

- Create and modify reservations.
- Associate clients with service providers.
- Set reservation dates and prices.
- Update reservation statuses.
- Search and browse reservations.

### 📊 Dashboard

The dashboard provides graphical representations of application data, including:

- Reservation trends over time.
- Reservations by professional activity.
- Client distribution by city.
- Service provider distribution by city.
- Reservation status distribution.

### 📁 History Management

- Display archived reservation records.
- Search historical data.
- Browse records using pagination.
- Export historical records to Excel through an external PHP endpoint.

### ⚙️ Settings

- Add new cities.
- Add professional activities.
- Change the application password.

## Technologies Used

| Technology        | Purpose                                           |
| ----------------- | ------------------------------------------------- |
| Java              | Application logic and object-oriented programming |
| JavaFX            | Desktop graphical user interface                  |
| FXML              | Interface layout and component definition         |
| CSS               | Interface styling                                 |
| MySQL             | Relational database                               |
| JDBC              | Database connectivity and SQL operations          |
| PreparedStatement | Parameterized SQL queries                         |
| BCrypt            | Password hashing                                  |
| FontAwesomeFX     | Graphical icons                                   |
| Eclipse IDE       | Development environment                           |

## Project Structure

```text
serviceapp/
│
├── libs/
│   ├── fontawesomefx-8.2.jar
│   ├── jBCrypt-0.4.1.jar
│   └── mysql-connector-java-8.0.27.jar
│
└── src/
    ├── application/
    │   ├── Controllers
    │   ├── Model classes
    │   ├── FXML interfaces
    │   ├── CSS stylesheets
    │   ├── Database connection
    │   └── Main.java
    │
    └── module-info.java
```

The application uses a controller-based structure to handle user interactions and connect the JavaFX interfaces to the database.

## Database

The application uses **MySQL** to store and manage its data.

Database connection is handled through JDBC using the `MysqlConnection` class.

The application uses database tables for entities such as:

- Users
- Clients
- Service providers
- Reservations
- Cities
- Professional activities
- Reservation history

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- JavaFX SDK
- MySQL Server
- Eclipse IDE or another Java IDE

### Setup

1. Clone the repository:

```bash
git clone https://github.com/karimamaayou/javafxapp.git
```

2. Open the project in Eclipse IDE.

3. Configure the JavaFX SDK and the required libraries.

4. Create and configure the MySQL database.

5. Update the database connection settings in `MysqlConnection.java` according to your local MySQL configuration.

6. Run `Main.java` to launch the application.

**Note:** The database schema is not included in this repository. The database must be configured separately before running the application.

The historical Excel export feature also relies on a separate PHP endpoint running locally.

## Project Context

This project was developed as a collaborative academic software development project.

It provided practical experience in:

- Object-oriented programming with Java.
- Desktop application development with JavaFX.
- Designing graphical interfaces using FXML and CSS.
- Relational database management with MySQL.
- Database integration using JDBC.
- Implementing CRUD operations.
- Organizing application code using controllers and model classes.
