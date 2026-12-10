
# Grocery List

A native Android application for managing grocery shopping lists, tracking expenses, and sharing products through WhatsApp.

## Overview

Grocery List is a mobile application designed to simplify grocery shopping and product organization.

Developed for the 2024 Technology Innovation Fair (FETIN) at the National Institute of Telecommunications (Inatel), the application allows users to manage shopping lists, track product quantities, calculate total expenses, and share their lists through WhatsApp.

The project explores native Android development, local data persistence, and mobile user interface design.

## Features

### Product Management

- Add products to a shopping list.
- View registered products.
- Update product information.
- Remove products.
- Adjust product quantities.

Each product can contain the following information:

| Field | Description |
| --- | --- |
| Name | Product name |
| Brand | Product manufacturer or brand |
| Price | Product unit price |
| Location | Product location |
| Quantity | Number of units |

### Shopping List

- Organized product visualization.
- Quantity management.
- Automatic calculation of the total shopping cost.
- Local data persistence.

### WhatsApp Integration

Users can share their shopping lists through WhatsApp by specifying a recipient's phone number.

### User Interface

The application uses Material Design 3 to provide a consistent and intuitive mobile experience.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Java |
| Platform | Android |
| Development kit | Android SDK |
| Database | SQLite |
| User interface | Material Design 3 |
| Sharing integration | WhatsApp |

## Architecture

The application combines Android activities, product models, and local database storage.

```mermaid
flowchart TD
    A[User] --> B[Android Activities]
    B --> C[Product Management]
    C <--> D[(SQLite Database)]
    B --> E[Shopping List]
    E --> F[Total Cost Calculation]
    E --> G[WhatsApp Sharing]
```

SQLite provides local persistence for shopping list data, while Android activities handle user interaction and application navigation.

## Getting Started

### Prerequisites

- Git
- Android Studio
- Android SDK
- Compatible Java Development Kit
- Android emulator or physical Android device

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/grocery-list.git
cd grocery-list
```

Open the project in Android Studio.

Allow Android Studio to synchronize the project dependencies and install any required Android SDK components.

### Run the Application

1. Start an Android emulator or connect a physical Android device.
2. Select the target device in Android Studio.
3. Build and run the application.

The application will open on the selected Android device.

## Usage

1. Open the application.
2. Add products to your shopping list.
3. Enter product information, including price and quantity.
4. View and manage the registered products.
5. Review the total shopping cost.
6. Share the shopping list through WhatsApp if needed.

## Project Structure

The main Android application components are organized as follows:

```text
grocery-list/
└── app/
    └── src/
        └── main/
            ├── java/
            │   └── com/
            │       └── example/
            │           └── crud_operations/
            │               ├── MainActivity.java
            │               ├── MyListActivity.java
            │               ├── ListActivity.java
            │               └── model/
            │                   └── Produtos.java
            └── res/
                ├── drawable/
                ├── layout/
                └── values/
```

| Component | Responsibility |
| --- | --- |
| `MainActivity.java` | Main application activity |
| `MyListActivity.java` | Shopping list activity |
| `ListActivity.java` | Product list activity |
| `Produtos.java` | Product data model |
| `drawable/` | Drawable resources |
| `layout/` | User interface layouts |
| `values/` | Application resource values and theme configuration |

## Academic Context

| Property | Description |
| --- | --- |
| Institution | National Institute of Telecommunications (Inatel) |
| Event | FETIN 2024 |
| Project type | Mobile application |
| Platform | Android |

The project explores practical software engineering concepts, including:

- Native mobile application development.
- Object-oriented programming with Java.
- CRUD operations.
- Relational database persistence.
- Mobile interface design.
- External application integration.

## References

- [Android Developers](https://developer.android.com/)
- [Java](https://www.java.com/)
- [SQLite](https://www.sqlite.org/)
- [Material Design 3](https://m3.material.io/)
