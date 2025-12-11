# Phase 2: Design & Structured Implementation Planning

## Technical Design Summary

### Architecture Overview

The testing infrastructure follows a modular design with clear separation of concerns:

1. **Infrastructure Layer**: Docker Compose orchestration for citrineOS and EVerest services
2. **Test Layer**: Pytest-based test suite with fixtures and test scenarios
3. **Analysis Layer**: Log parsing and validation modules
4. **Configuration Layer**: Centralized configuration management
5. **Reporting Layer**: Test report generation with detailed results

### Main Files, Classes, and Methods

#### Core Files Structure
```
everest-demo/
├── docker-compose.yml              # Docker orchestration
├── Dockerfile.citrineos            # citrineOS container (if custom needed)
├── Dockerfile.everest               # EVerest container (if custom needed)
├── setup.sh                        # Environment setup script
├── requirements.txt                 # Python dependencies
├── pytest.ini                      # Pytest configuration
├── test_config.yaml                # Test configuration
├── src/
│   ├── __init__.py
│   ├── config.py                   # ConfigLoader class
│   ├── log_analyzer.py             # LogAnalyzer class
│   │   ├── parse_citrineos_logs()
│   │   ├── parse_everest_logs()
│   │   ├── validate_message_sequence()
│   │   ├── check_for_errors()
│   │   └── validate_ocpp_schema()
│   └── report_generator.py         # ReportGenerator class
│       ├── generate_report()
│       └── format_results()
├── tests/
│   ├── __init__.py
│   ├── conftest.py                 # Pytest fixtures
│   │   ├── docker_compose_fixture()
│   │   ├── log_paths_fixture()
│   │   └── test_config_fixture()
│   ├── test_message_flow.py        # TestMessageFlow class
│   │   ├── test_boot_notification()
│   │   ├── test_authorize()
│   │   ├── test_start_transaction()
│   │   ├── test_stop_transaction()
│   │   ├── test_heartbeat()
│   │   └── test_status_notification()
│   └── test_authorization.py       # TestAuthorization class
│       ├── test_valid_idtag()
│       ├── test_invalid_idtag()
│       └── test_blocked_idtag()
├── scripts/
│   ├── analyze_logs.py             # Standalone log analysis script
│   └── check_errors.py             # Error detection script
├── test_data/
│   ├── valid_idtags.json
│   ├── invalid_idtags.json
│   └── ocpp_schemas/
│       └── ocpp_2.0.1_schema.json
└── README.md                        # Documentation
```

### Data Flow

**Input → Processing → Output**

```
1. SETUP PHASE:
   Input: Docker Compose configuration + Test configuration
   Processing: 
     - setup.sh validates prerequisites
     - Docker containers start (citrineOS, EVerest)
     - Services initialize and establish WebSocket connection
     - Log files are created and monitored
   Output: Running services with active log streams

2. TEST EXECUTION PHASE:
   Input: Test scenarios triggered via EVerest UI/API or test scripts
   Processing:
     - Pytest fixtures start test execution
     - Test scenarios send OCPP messages (BootNotification, Authorize, etc.)
     - Messages flow: EVerest → WebSocket → citrineOS
     - Responses flow: citrineOS → WebSocket → EVerest
     - All messages logged by both services
   Output: Complete message exchange logs

3. LOG ANALYSIS PHASE:
   Input: Log files from citrineOS and EVerest containers
   Processing:
     - LogAnalyzer.parse_citrineos_logs() extracts OCPP messages
     - LogAnalyzer.parse_everest_logs() extracts OCPP messages
     - LogAnalyzer.validate_message_sequence() checks order
     - LogAnalyzer.validate_ocpp_schema() validates structure
     - LogAnalyzer.check_for_errors() scans for ERROR/CRITICAL/FATAL
   Output: Parsed messages, validation results, error reports

4. REPORT GENERATION PHASE:
   Input: Analysis results + Test execution results
   Processing:
     - ReportGenerator aggregates all AC results
     - Formats pass/fail status for each AC
     - Generates error summary
     - Creates human-readable report
   Output: Test report (JSON/HTML/text) with all ACs validated
```

### Design Patterns Used

1. **Factory Pattern**: `TestScenarioFactory` creates different test scenarios (BootNotification, Authorize, etc.) with consistent interface
2. **Strategy Pattern**: `LogParserStrategy` interface with `CitrineOSLogParser` and `EVerestLogParser` implementations for different log formats
3. **Observer Pattern**: `LogWatcher` class monitors log files in real-time during test execution
4. **Template Method Pattern**: Base `TestScenario` class defines test execution template (setup → execute → verify → cleanup)
5. **Singleton Pattern**: `ConfigLoader` ensures single configuration instance across test suite

---

## Discrete Implementation Tasks

| Task ID | Task Description | Dependencies (Task IDs) | Estimated Effort (T-Shirt Size/Hours) | Output File(s) |
|:---:|:---|:---|:---|:---|
| **T1** | Create Docker Compose configuration with citrineOS and EVerest services, networks, and log volume mounts | None | Medium/3hr | `docker-compose.yml` |
| **T2** | Create environment setup script with prerequisites check, Docker validation, and directory structure creation | None | Small/1hr | `setup.sh` |
| **T3** | Implement configuration management module (ConfigLoader) with YAML parsing and environment variable support | None | Small/1hr | `src/config.py`, `test_config.yaml` |
| **T4** | Implement log analyzer module with parsers for citrineOS and EVerest logs, message extraction, and OCPP schema validation | T3 | Large/4hr | `src/log_analyzer.py`, `test_data/ocpp_schemas/` |
| **T5** | Implement error detection functionality in log analyzer (ERROR/CRITICAL/FATAL level detection and OCPP error message identification) | T4 | Medium/2hr | `src/log_analyzer.py` |
| **T6** | Create Pytest fixtures for Docker Compose lifecycle, log paths, and test configuration | T1, T3 | Medium/2hr | `tests/conftest.py`, `pytest.ini` |
| **T7** | Implement test_message_flow.py with test cases for BootNotification, Authorize, StartTransaction, StopTransaction, Heartbeat, and StatusNotification | T4, T6 | Large/4hr | `tests/test_message_flow.py` |
| **T8** | Implement test_authorization.py with test cases for valid, invalid, and blocked idTag scenarios | T4, T6 | Medium/2hr | `tests/test_authorization.py`, `test_data/valid_idtags.json`, `test_data/invalid_idtags.json` |
| **T9** | Implement report generator module with AC validation mapping and report formatting (JSON/HTML/text) | T4, T5 | Medium/2hr | `src/report_generator.py` |
| **T10** | Create standalone log analysis script and comprehensive README documentation with setup, execution, and troubleshooting guides | T4, T5, T9 | Medium/2hr | `scripts/analyze_logs.py`, `scripts/check_errors.py`, `README.md`, `requirements.txt` |

---

## Task Dependencies Graph

```
T1 (Docker Compose)
  └─> T6 (Pytest Fixtures)

T2 (Setup Script) [Independent]

T3 (Config Management)
  └─> T4 (Log Analyzer)
       └─> T5 (Error Detection)
            └─> T7 (Message Flow Tests)
            └─> T8 (Authorization Tests)
            └─> T9 (Report Generator)
                 └─> T10 (Scripts & Docs)

T6 (Pytest Fixtures)
  └─> T7 (Message Flow Tests)
  └─> T8 (Authorization Tests)
```

---

## Technical Implementation Notes

### Docker Configuration
- Use official citrineOS Docker images or build from source
- Use EVerest demo Docker image or build from source
- Configure network bridge for inter-container communication
- Mount log directories as volumes for host access
- Set environment variables for OCPP server URLs and charge point IDs

### Log Parsing Strategy
- citrineOS: Parse JSON logs, extract OCPP messages from WebSocket traffic
- EVerest: Parse structured logs, extract OCPP messages from OCPP module output
- Use regex patterns for log level detection (ERROR, CRITICAL, FATAL)
- Parse JSON payloads from log entries
- Handle multiline log entries and log rotation

### OCPP Message Validation
- Load OCPP 2.0.1 JSON schemas for each message type
- Validate message structure using jsonschema library
- Verify required fields are present
- Check message type matches expected type

### Test Execution Flow
1. Start Docker containers via fixture
2. Wait for services to be healthy (health check endpoints or log patterns)
3. Execute test scenario (trigger via EVerest UI API or direct message injection)
4. Wait for message exchange to complete
5. Analyze logs for message presence and correctness
6. Validate against ACs
7. Generate test result

### Error Detection
- Scan logs for log level keywords: ERROR, CRITICAL, FATAL, WARN
- Parse OCPP response messages for error codes: NotSupported, InternalError, ProtocolError, etc.
- Track error counts per service
- Report errors with context (timestamp, message type, error details)

---

## Status

**Phase**: 2 - Design & Structured Implementation Planning  
**Status**: ✅ Complete - Awaiting approval to proceed to Phase 3 (Development, Testing, and Hand-off)

---

*This implementation plan should be approved before proceeding to Phase 3 task execution.*

