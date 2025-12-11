# Technical Specification: citrineOS-EVerest Integration Testing

## Project Overview
Test citrineOS integrated with EVerest running on macOS through Docker. Verify that the message flow is complete and correct, including authorization, with scripted log analysis.

## Phase 1: Requirements Clarity & Specification

### Clarified Requirements Summary

1. **Test Framework**: Python with Pytest (recommended for log analysis and integration testing)
2. **Authorization**: Include Authorize/AuthorizeResponse messages in message flow verification
3. **Verification Method**: Scripted log analysis (parse and validate logs)
4. **Platform**: macOS with Docker
5. **Protocol**: OCPP 2.0.1

### Deliverables

- Test scripts (Pytest-based)
- Log checking/analysis scripts
- Docker Compose configuration
- Test configuration files
- Environment setup scripts
- README/documentation

---

## Acceptance Criteria (ACs)

| AC ID | Acceptance Criterion | Pass/Fail |
|:---:|:---|:---:|
| **AC1** | Docker Compose successfully starts citrineOS and EVerest containers on macOS | Pass/Fail |
| **AC2** | EVerest establishes WebSocket connection to citrineOS OCPP server | Pass/Fail |
| **AC3** | BootNotification message is sent from EVerest and received by citrineOS | Pass/Fail |
| **AC4** | BootNotificationResponse is returned from citrineOS with status "Accepted" | Pass/Fail |
| **AC5** | Authorize message is sent from EVerest with valid idTag and received by citrineOS | Pass/Fail |
| **AC6** | AuthorizeResponse is returned from citrineOS with authorization status (Accepted/Invalid/Blocked) | Pass/Fail |
| **AC7** | StartTransaction message is sent after successful authorization and received by citrineOS | Pass/Fail |
| **AC8** | StartTransactionResponse is returned from citrineOS with transactionId | Pass/Fail |
| **AC9** | StopTransaction message is sent from EVerest and received by citrineOS | Pass/Fail |
| **AC10** | StopTransactionResponse is returned from citrineOS with status "Accepted" | Pass/Fail |
| **AC11** | Heartbeat messages are exchanged periodically between EVerest and citrineOS | Pass/Fail |
| **AC12** | StatusNotification messages are sent from EVerest when connector status changes | Pass/Fail |
| **AC13** | Log analysis script parses all OCPP messages from citrineOS logs | Pass/Fail |
| **AC14** | Log analysis script parses all OCPP messages from EVerest logs | Pass/Fail |
| **AC15** | Log analysis script validates message sequence (Boot → Authorize → StartTransaction → StopTransaction) | Pass/Fail |
| **AC16** | Log analysis script validates message payload structure matches OCPP 2.0.1 schema | Pass/Fail |
| **AC17** | Log analysis script detects missing or out-of-order messages | Pass/Fail |
| **AC18** | Test scripts execute all test scenarios and generate test report | Pass/Fail |
| **AC19** | Test scripts handle authorization failure scenarios (invalid idTag) | Pass/Fail |
| **AC20** | All test scripts run successfully in Docker environment on macOS | Pass/Fail |
| **AC21** | Log analysis script detects no ERROR level messages in citrineOS logs during test execution | Pass/Fail |
| **AC22** | Log analysis script detects no ERROR level messages in EVerest logs during test execution | Pass/Fail |
| **AC23** | Log analysis script detects no CRITICAL or FATAL level messages in citrineOS logs | Pass/Fail |
| **AC24** | Log analysis script detects no CRITICAL or FATAL level messages in EVerest logs | Pass/Fail |
| **AC25** | Log analysis script identifies and reports any OCPP error messages (e.g., NotSupported, InternalError) in message responses | Pass/Fail |
| **AC26** | Test report includes error summary section showing zero errors for both citrineOS and EVerest | Pass/Fail |

---

## Risk Analysis: Edge Cases & Failure Points

### Edge Case 1: Apple Silicon (M1/M2/M3) Docker Compatibility
- **Risk**: Rosetta emulation can cause `Syscall pipe2() failed` errors when running EVerest
- **Mitigation**: Docker configuration to disable Rosetta emulation, with fallback to x86_64 compatible images

### Edge Case 2: WebSocket Connection Timing and Reconnection
- **Risk**: Race conditions if EVerest attempts to connect before citrineOS is fully ready
- **Mitigation**: Health check endpoints, retry logic with exponential backoff, and connection state validation

### Edge Case 3: Log Parsing Failures Due to Format Variations
- **Risk**: Different log formats, multiline messages, or encoding issues breaking log parsers
- **Mitigation**: Robust regex patterns, support for multiple log formats, and validation against OCPP 2.0.1 JSON schema

---

## Additional Deliverables (Beyond Test & Log Scripts)

1. **Docker Compose Configuration** (`docker-compose.yml`)
   - Services for citrineOS and EVerest
   - Network configuration
   - Volume mounts for logs

2. **Test Configuration Files** (`test_config.yaml` or `.env`)
   - OCPP server URLs
   - Charge point IDs
   - Test idTags
   - Log file paths

3. **Environment Setup Scripts** (`setup.sh`)
   - Prerequisites check
   - Docker environment validation
   - Directory structure creation

4. **README/Documentation** (`README.md`)
   - Setup instructions
   - Test execution guide
   - Troubleshooting

5. **Test Data Fixtures** (`test_data/`)
   - Valid/invalid idTags
   - Sample OCPP message payloads
   - Expected log patterns

6. **CI/CD Configuration** (optional) (`.github/workflows/test.yml`)
   - Automated test execution
   - Log artifact collection

---

## Message Flow to Verify

### Standard Charging Session Flow
1. **BootNotification** → BootNotificationResponse
2. **Authorize** (with idTag) → AuthorizeResponse
3. **StartTransaction** → StartTransactionResponse
4. **StatusNotification** (periodic updates)
5. **StopTransaction** → StopTransactionResponse
6. **Heartbeat** → HeartbeatResponse (periodic)

### Authorization Scenarios
- Valid idTag → AuthorizeResponse(status: "Accepted")
- Invalid idTag → AuthorizeResponse(status: "Invalid")
- Blocked idTag → AuthorizeResponse(status: "Blocked")

---

## Testing Framework Details

- **Primary Framework**: Python 3.9+ with Pytest
- **Log Analysis**: Python scripts using regex/json parsing
- **OCPP Validation**: JSON schema validation for OCPP 2.0.1 messages
- **Docker**: Docker Compose for orchestration

---

## Status

**Phase**: 1 - Requirements Clarity & Specification  
**Status**: ✅ Complete - Ready for Phase 2 (Design & Structured Implementation Planning)

---

*This specification document should be referenced during Phase 2 and Phase 3 implementation.*

