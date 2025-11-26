#
# 1. Introduction

This project is the design and implementation of a **Multiplayer Jeopardy Game System**, developed as an **individual submission** by **Kadie Bisnath** for the **Object-Oriented Programming II (OOP2)** course.

The system simulates a simplified but fully functional version of the Jeopardy game show.

Multiple players take turns selecting questions from various categories and point values, answering questions, and accumulating scores throughout the duration of the game.

Unlike a basic game implementation, this project was engineered as a **modular, extensible, and test-driven software system**, built using strong object-oriented design principles and recognized software engineering practices. Considerable emphasis placed on:

* Clean architecture and separation of concerns
* Use of design patterns
* Adherence to SOLID principles
* Robust validation and error handling
* Extensibility and maintainability
* Comprehensive unit testing

The system supports loading questions from multiple data formats **(CSV, JSON, and XML)** through a common parsing interface, logs all gameplay activity, and generates professional post-game reports in **TXT, PDF, and DOCX** formats.

##
## 1.1 Team

This project was completed **individually** by:
**Kadie Bisnath**

No additional contributors were involved in the design, implementation, testing or documentation of this system.

##
## 1.2 Project Overview

The **OOP2 Multiplayer Jeopardy Game** is a Java-based, console application that demonstrates advanced object-oriented programming and system design concepts.

The system:

* Supports multiple players (up to four)
* Manages turn rotation
* Tracks player scores
* Validates answers in real-time
* Records all gameplay activity for reporting and analysis
* Generates structured reports after each game

One of the key strengths of the project is its flexibility: questions are dynamically loaded from external files (CSV, JSON, XML), allowing new content to be added without modifying the system's source code.

The project is organized using a clean modular structure that separates:

* Models
* Game logic
* Parsing logic
* Reporting logic
* Logging
* Utilities

This ensures **maintainability, scalability**, and **extensibility**.

##
## 1.3 Project Scope

The **project scope** defines the overall boundaries of the assignment and the features that were required to be developed and delivered as part of the coursework.

The scope of this project is to design and develop a **console-based, object-oriented multiplayer Jeopardy game system** with the following capabilities:

### Included in Project Scope

* A console-based multiplayer Jeopardy game system
* A turn-based multiplayer system (minimum 1, maximum 4 players)
* Category-based questions with assigned point values
* Automatic player turn rotation
* Score tracking for each player
* Validation of answers (correct / incorrect)
* Gameplay history logging
* Full report generation in TXT, PDF, and DOCX formats
* Comprehensive unit testing of all core components.

### Out of Scope

* Graphical User Interface (GUI)
* Online Multiplayer or networking capabilities
* Database storage (all data is file-based)

The system runs entirely in a console environment and relies on **structured text files** for data input and report output.

##