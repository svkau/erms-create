# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is `erms-create`, a Python library for creating ERMS XML documents according to Church of Sweden specifications. The library provides two main modules:

- **core**: Standard ERMS functionality following DILCIS Board specifications
- **svk_arende**: Swedish Church adaptations for case files (ärendehandlingar)

## Architecture

The codebase uses a modular structure with clear separation between standard ERMS functionality and Swedish Church extensions:

```
src/erms_create/
├── core/                 # Standard ERMS implementation
│   ├── erms.py          # Main ERMS document class
│   ├── control.py       # Control section handling
│   ├── aggregation.py   # Aggregation (case/file) handling
│   ├── record.py        # Record handling
│   ├── elements.py      # Common XML elements (Dates, Agents)
│   └── value_lists.py   # Standard ERMS value lists
└── svk_arende/          # Swedish Church extensions
    ├── svk_erms.py      # SVK-specific ERMS wrapper
    ├── svk_case.py      # SVK case handling
    ├── svk_record.py    # SVK record handling
    ├── svk_extensions.py # SVK-specific XML extensions
    ├── validation.py    # SVK validation rules
    └── value_lists.py   # SVK-specific value lists
```

The core module provides standard ERMS functionality while svk_arende builds upon it with Swedish Church-specific validations, extensions, and convenience methods.

## Common Development Commands

### Testing
- Run all tests: `pytest`
- Run with coverage: `pytest --cov=erms_create --cov-report=html --cov-report=term-missing`
- Run specific test: `pytest tests/test_grundstruktur.py`
- Run test that creates XML output: `python tests/test_grundstruktur.py`

### Code Quality
- Format code: `black src/ tests/`
- Sort imports: `isort src/ tests/`
- Type checking: `mypy src/`
- Lint (combination): `black src/ tests/ && isort src/ tests/ && mypy src/`

### Development Setup
The project uses modern Python packaging with `pyproject.toml` and supports Python 3.8+. Dependencies are managed through standard pip/uv installation.

## Key Design Patterns

1. **Inheritance and Extension**: SVK classes inherit from core classes and extend functionality
2. **XML Generation**: Uses lxml for XML document creation with proper namespace handling
3. **Validation**: SVK module includes specific validation for Swedish Church requirements (case numbers, organization numbers)
4. **Convenience APIs**: Package provides both low-level control and high-level convenience functions

## Testing Approach

The test suite includes integration tests that verify the entire flow from object creation to XML output. The main test file `test_grundstruktur.py` validates:
- Core ERMS functionality
- SVK extensions and validation
- Integration between modules
- File output generation

When adding new features, follow the existing pattern of testing both individual components and their integration.