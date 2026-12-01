## 1.0.0-rc5 (2026-12-01)

### feat

- Detect if `param_key_` is present warn user and don't de-select tests

### Refactoring

- dont mark a test as xfail, de-select it
- a parameterized test will have min three params, so specifically check
- remove code path that cant be reached

## 1.0.0-rc4 (2026-10-30)

### Fixes

- Dont remove xfail mark from tests

## 1.0.0-rc3 (2026-01-19)

### Fixes

- min python version is 3.10 not 3.11

## 1.0.0-rc2 (2025-12-21)

## 1.0.0-rc1 (2025-12-21)

### BREAKING CHANGE

- Centurion ERP will not include whats in this plugin

### feat

- **hook**: Add  hook pytest_pycollect_makeitem
- **test**: added test suites from Centurion ERP

### Refactoring

- rename src -> pytest_simplified

## 0.1.0 (2025-12-21)

### Fixes

- **project**: corret entrypoint
