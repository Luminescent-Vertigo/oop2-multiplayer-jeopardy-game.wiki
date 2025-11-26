#
# Test Summary

The OOP2 Multiplayer Jeopardy Game System was validated using a comprehensive JUnit 5 test suite. The goal of the tests was to confirm correctness, reliability, and stability of all major components, while ensuring that the system behaves correctly under both normal and unexpected conditions.

The test suite applies both black-box testing (verifying expected behavior from inputs and outputs) and white-box testing (validating internal logic and control flow).

All tests are located in the `src/test/java` directory and executed using:

`mvn test`

##
## Testing Coverage

The following major subsystems were fully tested:

| Area Tested | Classes Covered |
|--------------|------------------|
| File Parsing | `CsvParser`, `JsonParser`, `XmlParser` |
| Data Models  | `Question`, `Category`, `Player` , `GameRecord` |
| Game Logic  | `QuestionBank`, `GameBoard`, `TurnManager` |
| Logging | `GameEventLogger` |
| Report Generation | `TxtReportGenerator`, `PdfReportGenerator`, `DocxReportGenerator` |

This confirms that all core features of the system were validated.

##
## Key Behaviors Verified

The tests confirmed that the system correctly:

* Loads valid question files (CSV, JSON, XML)
* Rejects malformed or invalid data files
* Stores question and player data accurately
* Rotates turns correctly between players
* Tracks and updates player scores correctly
* Marks used questions properly
* Logs gameplay events into structured files
* Generates reports in TXT, PDF, and DOCX formats
* Handles edge cases without crashing

Both valid and invalid input scenarios were tested to ensure robustness.

##
## Integration Testing

In addition to individual (unit) tests, an end-to-end game flow was simulated:

1. Questions were loaded from file
2. Players were created and registered
3. The game loop was executed
4. Turns, scoring, and history were recorded
5. A report was generated at the end

This confirmed that all components function correctly together as a complete system.


