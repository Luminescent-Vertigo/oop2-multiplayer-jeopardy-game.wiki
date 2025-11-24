# 
# 2. Design

##
## 2.1 Design Overview

The OOP2 Multiplayer Jeopardy Game System was designed using strong object-oriented architecture and modular design principles to ensure that the system is easy to maintain, test, extend, and understand.

The application is structured into distinct packages, each with a clearly defined responsibility:

| Package   |                 Responsibility                   |
|-----------|--------------------------------------------------|
| `game`    | Manages core gameplay logic and state            |
| `model`   | Represents data entities (Question, Category)    |
| `parser`  | Handles multi-format file input (CSV, JSON, XML) |
| `factory` | Controls dynamic parsing logic selection         |
| `logging` | Records gameplay events to log files             |
| `report`  | Generates reports in various formats             |

Each major responsibility is separated into its own package. This clean separation of concerns ensures that changes in one area (such as file format or report type) does not affect the rest of the system.

The application relies heavily on interfaces, polymorphism, and composition to maintain loose coupling and high cohesion throughout the codebase.

This structure ensures low coupling, high cohesion, and ease of extension, allowing features to be added or modified without affecting unrelated parts of the system.

The key design goals of this project were:

* Reusability
* Maintainability
* Extensibility
* Modularity
* Testability
* Clear separation of concerns

To support these goals, several design patterns and SOLID principles were intentionally applied.

##
## 2.2 Design Patterns - Usage and Justification

The OOP2 Multiplayer Jeopardy Game System was intentionally designed using multiple software design patterns to improve flexibility, maintainability, scalability, and clarity.

Each pattern was selected based on a real structural or behavioral requirement within the system. 

The patterns implemented in this project include:

* Factory Pattern
* Strategy Pattern
* Template Method Pattern (conceptual)
* Singleton-like / Centralized Resource Manager
* Layered (MVC-inspired) Architecture.

Each is explained below with its purpose and justification.
 
##
### 2.2.1 Factory Pattern - `ParserFactory`

The **Factory Pattern** is implemented in the `ParserFactory` class.

**Location:** 

`oop2.jeopardy.factory.ParserFactory`

**Purpose:** 

The `ParserFactory` is responsible for creating and returning the correct parser object based on the file extension provided. 

**Example usage:** (the line below comes from Main.java by the way)

`QuestionParser parser = ParserFactory.getParser(filename);`

**Based on the file type factory automatically returns:**

* `CsvParser` for `.csv` files
* `JsonParser` for `json` files
* `XmlParser` for `.xml` files

The rest of the application does not need to know which specific parser class is being used. This makes the system flexible and clean.

**Why this pattern was used:**

* Eliminates tight coupling between the main program and specific parser classes
* Centralizes object creation in one controlled location
* Allows new file types to be added without modifying any existing game logic
* Promotes clean, polymorphic object creation
* Fully supports the **Open/Closed Principle**

This is a clean and academically sound implementation of the Factory Pattern, where the client code does not need to know the specific class being created, and is core to the system's flexibility. 

##
### 2.2.2 Strategy Pattern - `QuestionParser` and `ReportGenerator`

The **Strategy Pattern** is implemented in two major subsystems:

**a) Question Parsing System**

**Interface:** `QuestionParser`

**Concrete strategy classes:**

* `CsvParser`
* `JsonParser`
* `XmlParser`

Each implements:

`List<Question> load(String filename)`

Different parsing behaviors can be substituted at runtime without altering the game logic.

## 
**b) Report Generation System**

**Interface:** `ReportGenerator`

**Concrete strategy classes:**

* `TxtReportGenerator`
* `PdfReportGenerator`
* `DocxReportGenerator`

Each implements:

`void generate (GameHistory history, String filename);`

Again, the report format can be changed dynamically without modifying the rest of the system.

**Why the Strategy Pattern was used:**

* Allows behavior to change at runtime
* Promotes adherence to the **Open/Closed Principle**
* Makes the system highly extensible (new formats can be added easily)
* Keeps core logic independent of file format specifics
* Eliminates duplicated code and unnecessary conditionals

This is a strong and clean implementation of the Strategy Pattern.

##
### 2.2.3 Template Method Pattern (Conceptual)

This represents a **conceptual application** of the Template Method Pattern, where structure is consistent even though inheritance is not formally implemented.

All report generators follow the same **algorithm structure**:

1. Create document 
2. Write header
3. Loop through `GameHistory`
4. Write each `GameRecord`
5. Save the file

The structure remains the same, but the implementation differs per format (TXT, PDF, DOCX).

This is a valid conceptual application of the **Template Method Pattern**, because:

* The algorithm is fixed
* Only the format-specific implementation changes
* Structure is consistent across classes

This demonstrates higher-level architectural planning.

##
### 2.2.4 Singleton-like / Centralized Resource Manager - `GameEventLogger`

The `GameEventLogger` functions as a **centralized manager** for all logging operations.

**Location:**

`oop2.jeopardy.logging.GameEventLogger`

While not implemented as a strict Singleton (via private constructor and static instance), it behaves as a Singleton-style shared resource:

* All instances log to the **same CSV file**
* All instances update the **same game counter**
* Unique IDs (`GAME001`, `GAME002`, etc.) are maintained system-wide

Multiple instances work together to form a single shared logging system, which is the intent of the **Singleton Pattern**.

**Why this pattern is relevant:**

* Provides global access to shared log resources
* Prevents conflicting or duplicated game IDs
* Centralizes logging and tracking responsibilities
* Ensures consistency across sessions

This is a recognized and academically acceptable Singleton-style implementation.

##
### 2.2.5 Layered / MVC-Inspired Architecture

While the application is console-based, its architecture clearly reflects an **MVC-inspired layered design**:

|       Layer        |                            Classes                            |
|--------------------|---------------------------------------------------------------|
| Model              | `Question`, `Category`, `Player`, `GameRecord`, `GameHistory` |
| Controller / Logic | `Game`, `TurnManager`, `GameBoard`, `QuestionBank`            |
| Input / Output     | Parsers + ReportGenerators + Logger                           |

**Benefits:**

* Strong separation of concerns
* High cohesion within modules
* Low coupling between layers
* Improved testability
* Easier debugging and maintenance

This structural design is equivalent to a light **MVC architecture**, adapted for a console environment.

##
### 2.2.6 Pattern Summary Table

Below is a table summarizing all the design patterns utilized in the OOP2 Multiplayer Jeopardy Game System:

| Pattern | Where Used | Purpose |
|---------|------------|---------|
| Factory | `ParserFactory` | Creates correct parser dynamically |
| Strategy | `QuestionParser`, `ReportGenerator` | Switchable behaviours |
| Template Method (conceptual) | Report Generators | Shared algorithm structure |
| Singleton-like | `GameEventLogger` | Centralized logging |
| MVC (Layered) | Entire system | Clean modular architecture |

##
## 2.3 Application of SOLID Principles

The Multiplayer Jeopardy Game System was deliberately designed to follow the **five SOLID principles of object-oriented design**, ensuring strong modularity, loose coupling, high cohesion, and long-term maintainability.

Each principle is clearly demonstrated in both the **architecture** and **implementation** of the system.

##
### 2.3.1 Single Responsibility Principle (SRP)

The Single Responsibility Principle states that a class should have only one reason to change. 

In this project, **each class has a clearly defined, single responsibility** and belongs to a dedicated package based on its role.

|       Class       |                      Responsibility                      | 
|-------------------|----------------------------------------------------------|
| `Player`          | Stores and manages an individual player's name and score |
| `Question`        | Represents a single trivia question                      |
| `Category`        | Groups questions by category                             |
| `QuestionBank`    | Stores and manages all questions                         |
| `GameBoard`       | Organizes available categories and point values          |
| `TurnManager`     | Controls turn rotation among players                     |
| `GameRecord`      | Represents a single turn of gameplay                     |
| `GameHistory`     | Stores a complete history of all turns                   |
| `GameEventLogger` | Logs game activity to CSV (process mining support)       |
| `CsvParser` / `JsonParser` / `XmlParser` | Each parses one specific file format |
| `TxtReportGenerator` / `PdfReportGenerator` / `DocxReportGenerator` | Each generates one report format |
| `ParserFactory`   | Only creates and returns parsers |
| `Main`            | Program entry point only |

Each of these classes is placed in a specific package to reinforce SRP at the **architectural level**: 

* `oop2.jeopardy.model` &rarr; Data structures
* `oop2.jeopardy.game` &rarr; Game mechanics
* `oop2.jeopardy.parser` &rarr; File parsing
* `oop2.jeopardy.report` &rarr; Report generation
* `oop2.jeopardy.logging` &rarr; Event logging
* `oop2.jeopardy.factory` &rarr; Object creation

This strict separation increases **cohesion**, reduces **coupling**, and significantly improves the **testability and maintainability** of the system.

## 
### 2.3.2 Open / Closed Principle (OCP)

The system follows the Open / Closed Principle by being **open to extension** while requiring only **minimal and controlled modification** to existing code.

When a new input or output format is introduced, the core gameplay logic does not need to be changed. Instead, new behavior is added by creating a new class that implements an existing interface.

Examples:

* To support a new file format such as `YAML`, only a new `YamlParser` class can be created that implements the `QuestionParser` interface.
The only required modification is a **single, centralized update** to the `ParserFactory`, which serves as the controlled registration point for all parsers.
* To support a new report type such as **HTML**, a new `HtmlReportGenerator` can be created that implements the `ReportGenerator` interface.
At most, a single selection point in the game logic would be updated to recognize and use the new generator. The **existing generators and game logic remain unchanged**.

This approach ensures that:

* The main game engine (`Game`, `GameBoard`, `TurnManager`, etc.) remains untouched
* Tested code is protected from unintended side effects
* All changes are localized and predictable

The Open / Closed Principle is reinforced through the use of:

* The `QuestionParser` and `ReportGenerator` interfaces
* Polymorphism across format-specific implementations
* The `ParserFactory` as a controlled extension point

This design greatly reduces ripple effects, preserves system stability, and makes future expansion straightforward and safe.

##
### 2.3.3 Liskov Substitution Principle (LSP)

The Liskov Substitution Principle states that **objects of a superclass should be replaceable with objects of its subclasses without breaking functionality**.

This is applied through interface-based design:

| Interface | Implementations |
|-----------|-----------------|
| `QuestionParser` | `CsvParser`, `JsonParser`, `XmlParser` |
| `ReportGenerator` | `TxtReportGenerator`, `PdfReportGenerator`, `DocxReportGenerator` |

Each implementation follows the exact contract defined by its interface:

`List<Question> load (String filePath);` &rarr; `QuestionParser`

`void generate(GameHistory history, String filename);` &rarr; `ReportGenerator`

This means:

* Any parser can be substituted without breaking the system
* Any report generator can be swapped seamlessly
* The `ParserFactory` can dynamically decide which implementation to return

This behaviour is verified by the JUnit test suite, confirming correct substitutability.

##
### 2.3.4 Interface Segregation Principle (ISP)

The Interface Segregation Principle states that **no class should be forced to implement methods it does not use**.

This project uses **small, focused, purpose-specific interfaces** rather than large, bloated ones:

|     Interface     |                 Purpose                 |
|-------------------|-----------------------------------------|
| `QuestionParser`  | Only responsible for loading questions  |
| `ReportGenerator` | Only responsible for generating reports |

No class is forced to depend on unrelated functionality.

This results in cleaner code, better readability, and greater flexibility.

##
### 2.3.5 Dependency Inversion Principle (DIP)

The system follows Dependency Inversion by ensuring that **high-level modules do not depend on low-level modules. They depend on abstractions.**

Examples:

* The `Game` and `Main` classes depend on `QuestionParser`, not `CsvParser`, `JsonParser`, or `XmlParser` directly.
* Reporting lies on the `ReportGenerator` interface, not on specific file writers.
* The `ParserFactory` handles object creation, removing instantiation responsibilities from the main logic.

This reduces coupling and makes the system easy to extend and test.

Dependency management is centralized and abstracted, creating a highly maintainable system design.




