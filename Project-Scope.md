# 2. Project Scope

The scope of this project is to design and implement a console-based, object-oriented Jeopardy game system that includes the following functionalities:

## 
## 2.1 Core Features:
* A turn-based multiplayer system (up to 4 players)
* A dynamically loaded question bank from external files
* Categorized questions with associated point values
* Automatic turn rotation among players
* Score tracking for each participant
* Detection of correct and incorrect answers
* Tracking of all gameplay history

##
## 2.2 Multi-Format Data Support

The system can load questions from:
* CSV files
* JSON files
* XML files

This is achieved using:
* A `QuestionParser` interface
* A `ParserFactory` that returns the correct parser dynamically
* Separate parser implementations for each file type:
> * `CsvParser`
> * `JsonParser`
> * `XmlParser`

All loaded questions are validated for:
* Non-empty category
* Non-empty question text
* Valid value (> 0)
* Exactly 4 options (A - D)
* Valid correct answer (A, B, C, or D)

##
## 2.3 Logging System

This game includes a GameEventLogger that automatically:
* Creates and maintains a CSV log file (`game_event_log.csv`)
* Generates a unique Game Case ID (e.g., GAME001, GAME002)
* Records:
> * Player ID
> * Activity performed
> * Timestamp
> * Category
> * Question value
> * Answer given
> * Result (Correct / Incorrect)
> * Score after play

This enables auditability and replay analysis of each session.

##
## 2.4 Report Generation

At the end of the game, a complete summary report can be generated in:
* TXT format
* PDF format
* DOCX format

Using the `ReportGenerator` interface and concrete implementations:
* `TxtReportGenerator`
* `PdfReportGenerator`
* `DocxReportGenerator`

The reports include:
* A timestamped header
* Game overview (total turns, correct / incorrect answers)
* Player score summaries
* Accuracy calculations
* Turn-by-turn breakdown
* Statistical highlights (most correct / incorrect answers)

## 
## 2.5 Testing and Reliability

A comprehensive JUnit test suite was implemented to ensure reliability and correctness, covering:
* All parser implementations
* Core models (`Question`, `Player`, `GameRecord`, etc.)
* Key logic controllers (`GameBoard`, `TurnManager`, `QuestionBank`, etc.)
* Logging functionality
* Report generators in all formats

Edge cases such as:
* Invalid files
* Missing fields
* Incorrect formats
* Empty datasets
* Null values 
were fully tested and handled

