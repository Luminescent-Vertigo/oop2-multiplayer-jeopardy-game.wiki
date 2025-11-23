# 1. Introduction

##
## 1.1 Project Overview

The OOP2 Multiplayer Jeopardy Game is a Java-based, object-oriented implementation of a simplified Jeopardy-style trivia game. 

The system supports multiple players, manages turn rotation, tracks scores, and generates structured reports of gameplay.

Questions are dynamically loaded from CSV, JSON, or XML file formats, allowing flexible content creation and future extension without changing the program logic.

The application is built using strong object-oriented design principles, clear separation of concerns, and multiple design patterns to ensure modularity, maintainability, and scalability.

This project was developed individually as part of the Object-Oriented Programming II (OOP2) course.

##
## 1.2 System Goals

The primary goals of this system are:
* To demonstrate strong object-oriented design (encapsulation, abstraction, modularity)
* To support dynamic loading of questions from CSV, JSON, and XML formats
* To apply relevant design patterns, including Factory and Strategy
* To track complete gameplay history using a dedicated history model
* To generate structured reports in TXT, PDF, and DOCX formats
* To provide a reliable and fully testable system using JUnit testing
* To maintain a clear and extensible project architecture

## 
## 1.3 System Scope

### Included in scope

* Turn-based multiplayer support (up to four players)
* Category-based questions and values
* Automatic player turn rotation
* Score calculation and tracking
* File-based question loading (CSV, JSON, XML)
* Gameplay logging
* Report generation (TXT, PDF, DOCX)
* Comprehensive unit testing

### Out of scope

* Graphical User Interface (GUI)
* Online multiplayer/network features
* Database storage (all data is file-based)
