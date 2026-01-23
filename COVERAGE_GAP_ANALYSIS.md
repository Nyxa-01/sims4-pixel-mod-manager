# Test Coverage Gap Analysis Report

**Generated:** 2026-01-23
**Current Overall Coverage:** 47.74%
**Target Coverage:** 85%+

---

## Executive Summary

The codebase has significant coverage gaps, primarily in:
1. **UI modules** (0% coverage due to GUI testing limitations)
2. **Platform-specific code paths** (Windows-only functionality)
3. **Error handling/recovery flows** across multiple modules
4. **Exception classes** (many specialized exceptions untested)

---

## 1. Coverage by Module Category

### Core Modules (Target: 90%+)

| Module | Current | Target | Gap | Priority |
|--------|---------|--------|-----|----------|
| `state_manager.py` | 96.43% | 90% | ✅ Met | - |
| `conflict_detector.py` | 93.16% | 90% | ✅ Met | - |
| `load_order_engine.py` | 88.89% | 90% | -1.11% | Medium |
| `scanner.py` | 83.70% | 90% | -6.30% | Medium |
| `mod_scanner.py` | 78.71% | 90% | -11.29% | High |
| `deploy_engine.py` | 74.02% | 90% | -15.98% | **Critical** |
| `security.py` | 68.32% | 90% | -21.68% | **Critical** |
| `installer.py` | 66.99% | 90% | -23.01% | **Critical** |
| `exceptions.py` | 53.37% | 90% | -36.63% | High |
| `load_order.py` | 100% | 90% | ✅ Met | - |

### Utils Modules (Target: 80%+)

| Module | Current | Target | Gap | Priority |
|--------|---------|--------|-----|----------|
| `logger.py` | 83.78% | 80% | ✅ Met | - |
| `backup.py` | 79.40% | 80% | -0.60% | Low |
| `config_manager.py` | 73.68% | 80% | -6.32% | Medium |
| `game_detector.py` | 67.03% | 80% | -12.97% | High |
| `process_manager.py` | 63.08% | 80% | -16.92% | High |
| `timeout.py` | 40.91% | 80% | -39.09% | **Critical** |
| `updater.py` | 0.00% | 80% | -80.00% | Medium* |

*updater.py requires tkinter, limited testability

### UI Modules (Target: 75%+)

| Module | Current | Target | Gap | Notes |
|--------|---------|--------|-----|-------|
| All UI modules | 0% | 75% | -75% | Requires tkinter environment |

---

## 2. Critical Coverage Gaps by Module

### 2.1 `deploy_engine.py` (74.02% → 90%)

**Missing Lines:** 90-91, 126, 148-149, 155, 163, 171, 211, 218-219, 276, 280-281, 307-309, 346-347, 354-363, 379-403, 423-425, 442-444, 457-458, 463-464, 507-509, 534, 573-574, 595-596, 611-617

**Untested Scenarios:**

| Scenario | Lines | Priority | Test Case Needed |
|----------|-------|----------|------------------|
| Rollback failure during transaction | 90-91 | Critical | `test_transaction_rollback_failure` |
| Active mods path not found | 126 | High | `test_deploy_invalid_source_path` |
| Junction creation (Windows) | 379-403 | Medium | `test_create_junction_windows` (skip on Linux) |
| Symlink creation failure | 423-425 | High | `test_create_symlink_failure` |
| Copy files with progress | 442-444, 457-458 | Medium | `test_copy_files_with_progress` |
| Hash validation failure | 507-509 | Critical | `test_deploy_hash_validation_failure` |
| Deployment method fallback chain | 346-363 | High | `test_deployment_method_fallback` |
| Concurrent deployment guard | 163, 171 | High | `test_concurrent_deployment_blocked` |

### 2.2 `security.py` (68.32% → 90%)

**Missing Lines:** 22, 33-47, 60-67, 140-142

**Untested Scenarios:**

| Scenario | Lines | Priority | Test Case Needed |
|----------|-------|----------|------------------|
| Default key path (Windows) | 33-34 | Medium | `test_default_key_path_windows` |
| Default key path (macOS) | 38-39 | Medium | `test_default_key_path_macos` |
| Default key path (Linux) | 40-41 | Low | `test_default_key_path_linux` |
| Key generation with Unix permissions | 60-67 | High | `test_key_generation_unix_permissions` |
| Decryption with invalid key | 140-142 | Critical | `test_decrypt_with_corrupted_key` |

### 2.3 `installer.py` (66.99% → 90%)

**Missing Lines:** 70, 92-97, 100-104, 109-113, 128-129, 135-137, 150-151, 162-164, 169-173

**Untested Scenarios:**

| Scenario | Lines | Priority | Test Case Needed |
|----------|-------|----------|------------------|
| Installation with existing file | 92-97 | High | `test_install_overwrite_existing` |
| CRC32 verification failure | 100-104 | Critical | `test_install_crc_mismatch` |
| Installation progress callback | 109-113 | Medium | `test_install_with_progress` |
| Partial installation cleanup | 135-137 | High | `test_install_cleanup_on_failure` |
| Nested archive extraction | 150-151, 162-164 | Medium | `test_install_nested_archive` |
| Invalid archive format | 169-173 | High | `test_install_invalid_archive` |

### 2.4 `timeout.py` (40.91% → 80%)

**Missing Lines:** 49-73, 79, 114-115, 119-130, 134-138, 142

**Untested Scenarios:**

| Scenario | Lines | Priority | Test Case Needed |
|----------|-------|----------|------------------|
| Windows threading timeout | 49-73 | Critical | `test_timeout_decorator_windows` |
| Timeout with exception propagation | 70-71 | High | `test_timeout_propagates_exception` |
| TimeoutContext on Windows | 119-130 | High | `test_timeout_context_windows` |
| TimeoutContext cleanup on exception | 134-138 | High | `test_timeout_context_cleanup` |
| Nested timeout handling | 142 | Medium | `test_nested_timeout_handling` |

### 2.5 `process_manager.py` (63.08% → 80%)

**Missing Lines:** 26-35, 48-70, 141-146, 171-175, 217-218, 226, 240-263, 277-278, 287-288, 296-304, 324, 361-362

**Untested Scenarios:**

| Scenario | Lines | Priority | Test Case Needed |
|----------|-------|----------|------------------|
| Admin check on Windows | 26-35 | Medium | `test_is_admin_windows` |
| Request admin elevation | 48-70 | Low | `test_request_admin_elevation` (Windows only) |
| Launcher detection | 141-146 | Medium | `test_detect_launcher_processes` |
| Graceful game close with timeout | 217-218, 226 | High | `test_close_game_graceful_timeout` |
| Force kill after graceful failure | 240-263 | Critical | `test_force_kill_after_graceful_fail` |
| Wait for exit with multiple processes | 296-304 | Medium | `test_wait_for_exit_multiple_processes` |

### 2.6 `exceptions.py` (53.37% → 90%)

**Missing Lines:** 78-85, 120, 123, 164-167, 170, 218-224, 276, 279, 324-327, 373, 376, 410-425, 454-469, 501-513

**Untested Exception Classes:**

| Exception | Priority | Test Case Needed |
|-----------|----------|------------------|
| `ModScanError` with path context | High | `test_mod_scan_error_with_context` |
| `DeployError` with affected mods list | High | `test_deploy_error_affected_mods` |
| `BackupError` with operation type | Critical | `test_backup_error_operations` |
| `HashValidationError` | Critical | `test_hash_validation_error` |
| `LoadOrderError` | High | `test_load_order_error` |
| `SecurityError` | Critical | `test_security_error` |
| `EncryptionError` | High | `test_encryption_error` |
| `GameProcessError` | Medium | `test_game_process_error` |
| `PathError` | High | `test_path_error` |

### 2.7 `game_detector.py` (67.03% → 80%)

**Missing Lines:** 96-101, 115-140, 149, 151, 156-159, 173, 180, 194-207, 231-236, 278, 291, 295, 297, 319, 328-330, 344, 354-355, 377-378, 392-394, 416-418

**Untested Scenarios:**

| Scenario | Lines | Priority | Test Case Needed |
|----------|-------|----------|------------------|
| Windows registry detection | 115-140 | Medium | `test_detect_via_registry` (Windows) |
| Steam installation detection | 194-207 | High | `test_detect_steam_installation` |
| EA App detection | 231-236 | Medium | `test_detect_ea_app_installation` |
| Version file parsing | 328-330, 344 | Low | `test_parse_game_version` |
| Cache invalidation | 377-378 | Medium | `test_detection_cache_invalidation` |

---

## 3. Test Cases by Priority

### Priority 1: CRITICAL (Must-Have for Production)

These test gaps represent significant risk to production stability:

```
1. test_transaction_rollback_failure          # deploy_engine.py:90-91
2. test_deploy_hash_validation_failure        # deploy_engine.py:507-509
3. test_decrypt_with_corrupted_key            # security.py:140-142
4. test_install_crc_mismatch                  # installer.py:100-104
5. test_timeout_decorator_windows             # timeout.py:49-73
6. test_force_kill_after_graceful_fail        # process_manager.py:240-263
7. test_backup_error_operations               # exceptions.py:164-167
8. test_hash_validation_error                 # exceptions.py (HashValidationError)
9. test_security_error                        # exceptions.py (SecurityError)
```

### Priority 2: HIGH (Required for Code Quality)

Important coverage for error handling and edge cases:

```
1. test_deploy_invalid_source_path            # deploy_engine.py:126
2. test_create_symlink_failure                # deploy_engine.py:423-425
3. test_deployment_method_fallback            # deploy_engine.py:346-363
4. test_concurrent_deployment_blocked         # deploy_engine.py:163,171
5. test_key_generation_unix_permissions       # security.py:60-67
6. test_install_overwrite_existing            # installer.py:92-97
7. test_install_cleanup_on_failure            # installer.py:135-137
8. test_install_invalid_archive               # installer.py:169-173
9. test_timeout_propagates_exception          # timeout.py:70-71
10. test_timeout_context_cleanup              # timeout.py:134-138
11. test_close_game_graceful_timeout          # process_manager.py:217-226
12. test_detect_steam_installation            # game_detector.py:194-207
13. test_mod_scan_error_with_context          # exceptions.py:78-85
14. test_deploy_error_affected_mods           # exceptions.py:120
15. test_path_error                           # exceptions.py
```

### Priority 3: MEDIUM (Recommended)

Coverage for platform-specific and edge cases:

```
1. test_create_junction_windows               # deploy_engine.py:379-403 (skip Linux)
2. test_copy_files_with_progress              # deploy_engine.py:442-458
3. test_default_key_path_windows              # security.py:33-34
4. test_default_key_path_macos                # security.py:38-39
5. test_install_with_progress                 # installer.py:109-113
6. test_install_nested_archive                # installer.py:150-164
7. test_timeout_context_windows               # timeout.py:119-130
8. test_nested_timeout_handling               # timeout.py:142
9. test_is_admin_windows                      # process_manager.py:26-35
10. test_detect_launcher_processes            # process_manager.py:141-146
11. test_wait_for_exit_multiple_processes     # process_manager.py:296-304
12. test_detect_via_registry                  # game_detector.py:115-140 (Windows)
13. test_detect_ea_app_installation           # game_detector.py:231-236
14. test_detection_cache_invalidation         # game_detector.py:377-378
15. test_load_order_error                     # exceptions.py
16. test_encryption_error                     # exceptions.py
17. test_game_process_error                   # exceptions.py
```

### Priority 4: LOW (Nice-to-Have)

Minimal risk, low complexity paths:

```
1. test_default_key_path_linux                # security.py:40-41
2. test_request_admin_elevation               # process_manager.py:48-70 (Windows)
3. test_parse_game_version                    # game_detector.py:328-344
```

---

## 4. Existing Test Failures (Pre-requisites)

Before adding new tests, these 25 failing tests must be fixed:

### Test Implementation Issues
- `test_initialization` - Incorrect assertion for `close_launchers`
- `test_initialization_with_launcher_close` - Missing constructor parameter
- `test_close_game_safely_force_kill` - Mock setup issue
- `test_wait_for_game_exit_timeout` - `time.time()` mock causing StopIteration

### Test Expectation Mismatches
- `test_rollback` - File existence assertion
- `test_validate_structure_valid` - Boolean return expectation
- `test_thread_safety` - Empty result list
- Multiple backup tests - Backup count/metadata assertions

### Environment Issues
- `test_detect_and_validate_game_install` - Missing `winreg` module
- `test_json_output_format` - JSON parsing extra data
- `test_log_rotation_size_limit` - Missing log file

---

## 5. Coverage Targets Summary

| Category | Current | Target | Gap to Close |
|----------|---------|--------|--------------|
| **Core Modules** | 79.6% avg | 90% | +10.4% |
| **Utils Modules** | 58.3% avg | 80% | +21.7% |
| **UI Modules** | 0% | 75% | +75% |
| **Overall** | 47.74% | 85% | +37.26% |

### Achievable Without UI Testing

Excluding UI modules (which require special test infrastructure):

| Category | Current | Target | Achievable |
|----------|---------|--------|------------|
| Core + Utils | ~68% | 85% | Yes |

---

## 6. Recommended Test Implementation Order

### Phase 1: Fix Failing Tests (Week 1)
1. Fix mock setup in `test_process_manager.py`
2. Fix assertions in `test_backup.py`
3. Fix test expectations in `test_deploy_engine.py`
4. Fix logger tests timing issues

### Phase 2: Critical Path Coverage (Week 2)
1. Add transaction/rollback tests for `deploy_engine.py`
2. Add CRC/hash validation tests for `installer.py`
3. Add encryption error tests for `security.py`
4. Add all exception class tests

### Phase 3: Error Handling Coverage (Week 3)
1. Add timeout tests (platform-specific)
2. Add process manager edge cases
3. Add game detector failure modes
4. Add backup/restore error scenarios

### Phase 4: Platform-Specific Tests (Week 4)
1. Add Windows-specific tests with `@pytest.mark.windows`
2. Add Unix/Linux permission tests
3. Add macOS path tests
4. Configure CI to run platform-specific tests

---

## 7. Test Infrastructure Recommendations

### For UI Testing
```python
# conftest.py addition
@pytest.fixture
def mock_tk_root(monkeypatch):
    """Mock tkinter for headless testing."""
    mock_tk = MagicMock()
    monkeypatch.setattr('tkinter.Tk', mock_tk)
    return mock_tk
```

### For Platform-Specific Tests
```python
# conftest.py addition
import platform

windows_only = pytest.mark.skipif(
    platform.system() != "Windows",
    reason="Windows-only test"
)

unix_only = pytest.mark.skipif(
    platform.system() == "Windows",
    reason="Unix-only test"
)
```

### For Timeout Testing
```python
# Use threading events instead of time.time() mocking
@pytest.fixture
def mock_timeout_signal(monkeypatch):
    """Mock signal-based timeout for testing."""
    # Implementation for controlled timeout testing
```

---

## Appendix: Missing Lines Summary

```
src/core/deploy_engine.py:     90-91, 126, 148-149, 155, 163, 171, ...
src/core/security.py:          22, 33-47, 60-67, 140-142
src/core/installer.py:         70, 92-97, 100-104, 109-113, 128-137, ...
src/core/exceptions.py:        78-85, 120, 123, 164-167, 218-224, ...
src/core/mod_scanner.py:       141, 144, 154-156, 208-209, 298-300, ...
src/core/load_order_engine.py: 75-76, 90-92, 99-101, 136-137, 406-408
src/utils/timeout.py:          49-73, 79, 114-115, 119-130, 134-142
src/utils/process_manager.py:  26-35, 48-70, 141-146, 217-218, 240-263
src/utils/game_detector.py:    96-101, 115-140, 194-207, 231-236, ...
src/utils/config_manager.py:   113-120, 128-139, 162-164, 200-202, ...
src/utils/backup.py:           99-100, 157-159, 199-202, 320-321, ...
```
